# openvsp-mcp-api

An MCP server that exposes the official [OpenVSP](https://openvsp.org) Python
API — the `openvsp` module shipped with the binary release — rather than
shelling out to the `vsp` CLI. Agents get parametric aircraft geometry, mass
properties, wetted areas, VSPAERO polars and CAD export as ordinary tools.

Tested against OpenVSP 3.57.1 and 3.51.2 on macOS ARM64. The two give different
numbers for the same model: see [Control numbers](#control-numbers) before
comparing results across versions.

## Install

OpenVSP itself is not on PyPI. Install the binary release from
[openvsp.org/download.php](https://openvsp.org/download.php), then install its
Python packages into a virtualenv:

```bash
uv venv --python 3.13 .venv
cd /Applications/OpenVSP/python && VIRTUAL_ENV=/path/to/.venv uv pip install -r requirements.txt
VIRTUAL_ENV=/path/to/.venv uv pip install "mcp>=2.0"
```

Register the server:

```bash
claude mcp add openvsp --scope user -- /path/to/.venv/bin/python /path/to/vsp-mcp/vsp_mcp.py
```

## Choosing the OpenVSP version

Keep one virtualenv per OpenVSP version. The server re-runs itself under the
interpreter it is told to use, so the registration above never changes:

1. `OPENVSP_PYTHON`, if set in the environment;
2. otherwise the path in `.openvsp-python`, a one-line file next to
   `vsp_mcp.py` (not tracked by git);
3. otherwise the interpreter it was started with.

Switch to another version:

```bash
echo /path/to/.venv-3.57.1/bin/python > .openvsp-python
```

Switch back to the registered one:

```bash
rm .openvsp-python
```

Then start a new client session: a running server keeps its version. `vsp_info`
reports the version in use. A path that does not exist stops the server rather
than silently computing with another version.

## Transports

Stdio is the default and needs no flags — each client gets its own OpenVSP
process and its own model.

Building geometry and running VSPAERO costs seconds, so it is often better to
keep one OpenVSP process warm and let several clients talk to it over HTTP:

```bash
python vsp_mcp.py --transport streamable-http --port 8000
```

`--transport sse` is also available, along with `--host`, `--port`, `--path`,
and `--describe` to print the tool list without starting the server.

Two things to keep in mind before exposing it:

- **All HTTP clients share one model.** That is the point — but it also means
  one client calling `vsp_new_model` discards what another was working on.
  Coordinate, or give each client its own stdio server.
- **There is no authentication, and `vsp_run_api_script` executes arbitrary
  Python.** The default bind is loopback for that reason. Only bind wider on a
  network you trust.

Verify:

```bash
python tests/e2e.py      # common path, about a minute
python tests/system.py   # every tool, geom type, export format and analysis
```

The tests check the OpenVSP version of the interpreter that runs them and ignore
`.openvsp-python`, so run them once with each virtualenv.

## Tools

**Model** — `vsp_info`, `vsp_new_model`, `vsp_open_model`, `vsp_save_model`

**Geometry** — `vsp_list_geoms`, `vsp_add_geom`, `vsp_delete_geom`

**Parameters** — `vsp_list_parms`, `vsp_get_parms`, `vsp_set_parms`

**Sets** — `vsp_list_sets`, `vsp_assign_set`

**Analysis** — `vsp_list_analyses`, `vsp_describe_analysis`, `vsp_run_analysis`,
`vsp_mass_properties`, `vsp_comp_geom`, `vsp_vspaero_sweep`

**Output** — `vsp_export` (STL, STEP, IGES, OBJ, X3D, DXF, SVG, GMSH, VSPGEOM,
CART3D, NASCART, POVRAY, BEM, airfoil formats)

**Escape hatch** — `vsp_run_api_script` runs Python against the live model, for
the ~1700 API functions without a dedicated tool.

`vsp_run_analysis` reaches every analysis OpenVSP registers — ParasiteDrag,
WaveDrag, CfdMeshAnalysis, Projection, DegenGeom and the rest — with
`vsp_describe_analysis` to discover inputs.

The server keeps one model in memory across calls, so tools compose: add a
wing, tweak parameters, sweep, export.

## Pitfalls this server handles for you

Each of these was found by testing against a live model, and each produced
wrong answers rather than an error.

**Analyses leave mesh residue.** CompGeom, MassProp, VSPAERO and mesh exports
each add a MeshGeom to the model as a side effect. Left in place they
accumulate and get pulled into every later analysis and export — repeating an
export three times grew one STL from 259 KB to 181 MB. New mesh components are
deleted automatically; pass `keep_mesh=true` to keep them.

**VSPAERO needs thin and thick surfaces separated.** VSPAERO 7.x dropped the
old `AnalysisMethod` input. Instead it solves wings and props as a vortex
lattice (*thin*) and bodies with panels (*thick*), through two separate
geometry sets. A component in both sets duplicates the geometry and the solver
aborts with SIGABRT. `vsp_vspaero_sweep` classifies by component type,
reports the split it chose, and explains what to fix when the solver produces
no polar; override with `thin_geom_set` / `thick_geom_set` and `vsp_assign_set`.

**Results accumulate across the session.** `FindLatestResultsID` happily
returns a polar from an earlier sweep, so a failed run could hand back stale
numbers as if they were current. The polar count is checked before and after.

**Section parameters need their indexed group name.** `GetParmGroupName`
reports a wing section's parameters under `XSec`, but `GetParm` only resolves
them under `XSec_0` / `XSec_1`. Listing by the former produced duplicate names
that could not be written back. The server reports
`GetParmDisplayGroupName`, so any listing feeds straight into a write.

**Two calls abort the process outright.** A C++ abort cannot be caught, so it
kills the server and the model in memory with it. Both known triggers are now
refused before they reach OpenVSP:

- The IGES writer aborts when the export path has no file extension. A default
  extension is appended for every format.
- `EmintonLord` aborts unless `X_vec` and `Area_vec` are non-empty arrays of
  equal length.

**A failed open used to destroy the model.** `ReadVSPFile` clears the model
before parsing and has no way to fail cleanly, so opening a missing or corrupt
path left you with nothing. The file is checked for existence and a
`Vsp_Geometry` root before anything is cleared.

**Some analyses stop working after a slicing analysis.** Once MassProp,
CompGeom or PlanarSlice has run, `WaveDrag` returns an empty results id for the
rest of the session. That surfaced as `GetAllDataNames::Invalid ID`; it is now
an explanatory error telling you to run it earlier or reset with
`vsp_new_model`.

**BEM export needs a propeller.** `ExportFile` writes nothing at all unless
`SetBEMPropID` was called first. `vsp_export` picks the first Propeller in the
model, or takes one via `geom_id`.

## Other things worth knowing

**Parameters are driver-based.** A wing's span, area, chord and aspect ratio are
linked; setting one recomputes the others, and not every combination is
directly settable. `vsp_set_parms` returns the values actually applied — read
them rather than assuming the write took. To choose which three quantities
drive a section, call `SetDriverGroup` through `vsp_run_api_script`.

**Reference quantities decide your coefficients.** `vsp_vspaero_sweep` takes
Sref/bref/cref from the first Wing in the model unless you pass them
explicitly, and reports which it used in the `reference` field. Coefficients
are only meaningful against the area actually used.

**Solver output goes to stderr**, so it never corrupts the JSON-RPC stream.
When a sweep fails, that is where the reason is.

## Validation

Checked against NACA TR-1208 (45° swept wing, aspect ratio 8.02), the test case
OpenVSP ships as its own API tutorial: CL linear in alpha, CD positive and
quadratic, and CL_alpha ≈ 0.068/deg against a DATCOM estimate of 0.065/deg,
rising with aspect ratio as expected.

Reproducing the planform from the report's dimensions gives aspect ratio 8.000
and MAC 16.670 against the published 8.02 and 16.672. OpenVSP's own shipped
`TR1208.vspscript` does *not* reproduce it — the four defects found along the
way are fixed in [OpenVSP/OpenVSP#384](https://github.com/OpenVSP/OpenVSP/pull/384).

## Control numbers

`tests/system.py` pins these per version, to 5e-6. Models are the default WING
and the default FUSELAGE; the polar is Mach 0.2, alpha 0/2/4/6, `ReCref` 1e7,
`Vinf` 100, 5 wake iterations.

| Quantity | 3.51.2 | 3.57.1 | Why it changed |
|---|---|---|---|
| Registered analyses | 21 | 22 | `FeaMeshExport` was added. Measured by comparing the lists. |
| Wing CDo | 0.005146, 0.005303, 0.005775, 0.006554 | 0.009828, 0.009983, 0.010445, 0.011210 | Reynolds fix, see below. Measured. |
| Wing CLtot | 0, 0.159030, 0.317737, 0.475811 | 0, 0.158866, 0.317411, 0.475322 | Same fix, through the viscous part of lift. Measured. |
| Wing CDi | 0, 0.001077, 0.004300, 0.009653 | same | |
| Wing wet area / volume | 91.681623 / 8.497483 | same | |
| Wing mass, 100 slices | 8.497402 | 8.497457 | 3.57.1 is closer to the CompGeom volume 8.497483 (measured). Attributed to "Fix Mass Properties calculation" in the 3.52.0 notes; the commit was not isolated. |
| Fuselage wet area / volume | 230.537230 / 143.981215 | 230.992515 / 144.421254 | The default surface itself changed, see below. Measured. |

**Reynolds number.** 3.51.2 effectively solved at `ReCref` x `Vinf`, 100 times
the number asked for at the default `Vinf`, which understated parasite drag.
Upstream commit `b6e02c8b7` (first released in 3.52.0) fixed it. Running 3.57.1
with `ReCref` 1e9 reproduces every 3.51.2 polar value above exactly. Checked at
`Vinf` 100 only.

**Fuselage shape.** Upstream commit `c8d0cf895` (3.53.0) samples the skinning
controls four times as densely. A 3.57.1 build without it and without the
neighbouring `3f3df3c94` gives the 3.51.2 area and volume to the last digit;
putting `c8d0cf895` back gives the 3.57.1 ones. Refining the mesh does not
remove the difference.

**Not pinned: lift of a thin wing crossing a thick fuselage.** The default
FUSELAGE plus a WING of span 8, both at the origin, gives CL(0) = -0.367 on
3.51.2 and 0.0001 on 3.57.1. This is not a version improvement. Given the same
mesh, both solvers return the same inviscid lift, and *both* versions fail the
same way when the wing moves by 0.001 or 0.1 or, at the same place, the fuselage
mesh is refined. For a symmetric model, reject a sweep where CL(0) is not close
to 0 or CDi is clearly negative, and repeat it with the wing slightly moved.
The mechanism was not established.

## License

MIT
