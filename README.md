# HUNEM_RPM

**In-core fuel management workbench** for the linear reactivity model, power-sharing nodal solvers
and genetic-algorithm loading-pattern optimization of pressurized water reactors.

**Dr. Erhan Şenlik · Prof. Dr. Mehmet Tombakoğlu** — Hacettepe University, Department of Nuclear Engineering

<p align="center"><img src="images/core3d-power.png" width="100%" alt="3-D cut-away of the Almaraz-II core coloured by relative power"></p>

## Downloads

| File | Platform |
|---|---|
| [`bin/hunem_rpm-linux-x86_64`](bin/hunem_rpm-linux-x86_64) | Linux x86-64 (glibc ≥ 2.28, X11 or Wayland) |
| [`bin/hunem_rpm-windows-x86_64.exe`](bin/hunem_rpm-windows-x86_64.exe) | Windows 10/11 x86-64 |
| [`docs/HUNEM_RPM-book.pdf`](docs/HUNEM_RPM-book.pdf) | Book: *In-Core Fuel Management with the Linear Reactivity Model — Theory, Solvers and the HUNEM_RPM Workbench* |
| [`bin/SHA256SUMS`](bin/SHA256SUMS) | checksums |

No installation is needed. On Linux make the file executable first:

```bash
chmod +x hunem_rpm-linux-x86_64
./hunem_rpm-linux-x86_64
```

HUNEM_RPM prepares the input decks, runs the solvers (1DNodal, RPM, RPM-Genetic, RPM-Hex) on the
local computer or on a remote host over SSH, monitors them and visualises the results. The solvers
are separate programs and are not distributed here.

## The workbench

<p align="center"><img src="images/welcome.png" width="100%" alt="Main window"></p>

Ribbon commands, a **Model Builder** tree, the **Settings** of the selected node, dockable
**Graphics / 3D Core / Plots / Results / Input Files** panels and **Messages / Problems / Progress**
below — the layout of engineering workbenches.

### Interactive loading-pattern editor
Paint fuel with the mouse, pick with a right click, inspect a node with Ctrl+click, zoom and pan.
The inventory, enrichment and burnable-absorber totals update while you edit; the full-core view
unfolds the 1/8 symmetry and highlights all symmetric copies of the hovered position.

<p align="center"><img src="images/square-editor.png" width="49%" alt="Octant editor"> <img src="images/square-fullcore.png" width="49%" alt="Full-core view"></p>

### 3-D cut-away of the reactor
17×17 assemblies with rod lattice, spacer grids and nozzles, the core baffle, support plate, thermal
shield, core barrel and the pressure vessel with heads, flange and loop nozzles. Colour by fuel type,
enrichment, power (with axial shape) or burnup; orbit, zoom and hide components.

<p align="center"><img src="images/core3d.png" width="49%" alt="3-D view by fuel type"> <img src="images/core3d-dark.png" width="49%" alt="3-D view, dark theme"></p>

### Results and plots
Depletion states and genetic-algorithm generations can be animated; all plots zoom, pan and report
values under the cursor, and tables export to CSV.

<p align="center"><img src="images/square-plots.png" width="49%" alt="Depletion plots"> <img src="images/ga-plots.png" width="49%" alt="GA convergence"></p>

### Validation with physics-based explanations
Inputs are checked continuously: inventories that cannot be placed with octant symmetry, objective
weights that reward short cycles, power inputs outside the validity range of the assembly data, and
more.

<p align="center"><img src="images/ga-objective.png" width="49%" alt="Objective with warning"> <img src="images/problems.png" width="49%" alt="Problems panel"></p>

### Worked examples and other geometries
Every worked example of the book is a template. A hexagonal VVER-1000 sector compares calculated and
measured assembly power.

<p align="center"><img src="images/templates.png" width="49%" alt="Template gallery"> <img src="images/hex-plots.png" width="49%" alt="VVER-1000 comparison"></p>

## Command line

```text
hunem_rpm [PROJECT.hunem]                     open the workbench
hunem_rpm --demo OUT.hunem                    write a project with all worked examples
hunem_rpm --validate PROJECT.hunem            check every model
hunem_rpm --deck PROJECT.hunem MODEL DIR      write the input deck of a model
hunem_rpm --run PROJECT.hunem MODEL [DIR]     run a model with its configured solver
```

## The book

[`docs/HUNEM_RPM-book.pdf`](docs/HUNEM_RPM-book.pdf) covers one-and-a-half-group diffusion, the linear
reactivity model, power-sharing nodal equations, boron search and depletion, surrogate assembly data
and their validity domain, genetic-algorithm optimization and the pitfalls of objective functions,
the software, worked examples and the verification of the codes.

## License

The HUNEM_RPM binaries are distributed under the MIT License — see [LICENSE](LICENSE).
