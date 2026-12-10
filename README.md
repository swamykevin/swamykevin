# Kevin Savio Swamy

**Aeronautical Engineer | Computational Fluid Dynamics | Computational Aerodynamics | Aeroacoustics**

[M.Sc. Aeronautical Engineering — Linköping University](https://liu.se/en) · Mumbai, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kevinsswamy/) [![GitHub](https://img.shields.io/badge/GitHub-Research%20Projects-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/swamykevin?tab=repositories)

## About me

I am an aeronautical engineer with research experience in computational fluid dynamics (CFD), computational aeroacoustics (CAA), turbulence modelling and unsteady aerodynamic flows. My work combines numerical formulation, solver implementation, high-fidelity flow analysis and verification and validation to investigate fluid-dynamic and fluid–structure–acoustic phenomena.

During my research at BITS Pilani, Goa, I developed finite-element LPCE–ALE formulations for moving-boundary hydroacoustics in MATLAB and C++, implemented dynamic-mesh methodologies and Fluent UDFs for morphing hydrofoils, and investigated ship airwakes using RANS and hybrid RANS–LES approaches.

I am interested in doctoral research and engineering R&D opportunities involving computational and experimental fluid mechanics, with particular emphasis on turbulence, aerodynamics, heat transfer, aeroacoustics and fluid–structure interaction.

## Research interests

- Turbulence, turbulence modelling and high-fidelity CFD
- Computational and experimental aerodynamics
- Convective heat transfer and thermal-fluid systems
- Computational aeroacoustics and hydroacoustics
- Fluid–structure interaction and moving/deforming meshes
- Numerical methods, scientific computing and verification & validation

## Interactive computational engineering portfolio

The following projects combine MATLAB implementations, documented numerical methods and browser-based applications. Explore the source code or launch a simulation to investigate flow fields, parameter sensitivity and numerical reference solutions where supported.

### Incompressible flow and numerical methods

| Project | Numerical methodology | Source | Simulation |
| --- | --- | :---: | :---: |
| Start-up Couette flow | Explicit RK2, implicit BDF2, transient analytical validation | [Code](https://github.com/swamykevin/Couette-Flow-Explicit-Implicit) | [Launch](https://swamykevin.github.io/Couette-Flow-Explicit-Implicit/) |
| 2D CFD boundary conditions | Staggered finite volumes, SIMPLE, cavity and channel flows, flat plate | [Code](https://github.com/swamykevin/CFD-Boundary-Conditions-2D) | [Launch](https://swamykevin.github.io/CFD-Boundary-Conditions-2D/) |
| Steady cylinder flow | Body-fitted finite volumes and coupled Navier–Stokes; live potential-flow initializer | [Code](https://github.com/swamykevin/Steady-Cylinder-Flow-CFD) | [Launch](https://swamykevin.github.io/Steady-Cylinder-Flow-CFD/) |

### Compressible and supersonic flow

| Project | Numerical methodology | Source | Simulation |
| --- | --- | :---: | :---: |
| De Laval nozzle | Conservative quasi-1D Euler equations, MacCormack, normal shock capturing | [Code](https://github.com/swamykevin/De-Laval-Nozzle-CFD) | [Launch](https://swamykevin.github.io/De-Laval-Nozzle-CFD/) |
| Oblique shock | Space and pseudo-time marching, weak-shock analytical reference | [Code](https://github.com/swamykevin/Oblique-Shock-Space-Time-Marching) | [Launch](https://swamykevin.github.io/Oblique-Shock-Space-Time-Marching/) |
| Prandtl–Meyer expansion | Space and pseudo-time marching, analytical expansion theory | [Code](https://github.com/swamykevin/Expansion-Wave-Space-Time-Marching) | [Launch](https://swamykevin.github.io/Expansion-Wave-Space-Time-Marching/) |
| Supersonic flat plate | 2D compressible Navier–Stokes, isothermal and adiabatic walls | [Code](https://github.com/swamykevin/Supersonic-Flat-Plate-CFD) | [Launch](https://swamykevin.github.io/Supersonic-Flat-Plate-CFD/) |

### Computational aerodynamics and aeroacoustics

| Project | Numerical methodology | Source | Simulation |
| --- | --- | :---: | :---: |
| 2D panel methods | Constant-source/linear-vortex and Hess–Smith methods | [Code](https://github.com/swamykevin/Panel-Methods-2D) | [Launch](https://swamykevin.github.io/Panel-Methods-2D/) |
| 3D panel methods | Horseshoe vortex lattice and source–doublet panel methods | [Code](https://github.com/swamykevin/Panel-Methods-3D) | [Launch](https://swamykevin.github.io/Panel-Methods-3D/) |
| FW–H aeroacoustics | OpenCFD-FWH MATLAB port; harmonic surface integration for manufactured acoustic benchmarks in the browser | [Code](https://github.com/swamykevin/FWH-Aeroacoustics-MATLAB) | [Launch](https://swamykevin.github.io/FWH-Aeroacoustics-MATLAB/) |

> **Scope and limitations:** Browser applications are intended for interactive numerical exploration. Some are adaptations of the original MATLAB solvers. The cylinder website computes potential flow live and supports visualization of exported viscous-flow results; the FW–H browser version supports periodic manufactured benchmarks rather than arbitrary CFD snapshots. Input ranges are not validated operating envelopes. Consult the individual repositories for assumptions, stability constraints, validation, limitations, licenses and original author attribution. Live links depend on successful GitHub Pages deployment.

## Technical capabilities

| Area | Methods and tools |
| --- | --- |
| Programming & scientific computing | MATLAB, C, C++, Python, Bash, Git, Linux |
| CFD & turbulence | Incompressible and compressible flows, RANS, URANS, LES, DDES, SAS |
| Numerical methods | FDM, FVM, FEM, ALE, SIMPLE, MacCormack, implicit and explicit time integration |
| Aerodynamics & acoustics | Panel methods, VLM, LPCE–ALE, FW–H, moving-boundary hydroacoustics |
| CFD & multiphysics tools | ANSYS Fluent, ANSYS CFX, OpenFOAM, COMSOL Multiphysics |
| Meshing & visualization | ANSA, ICEM CFD, Gmsh, ParaView, Tecplot |
| Engineering workflows | Dynamic meshes, Fluent UDFs, HPC, mesh/time-step sensitivity, verification and validation |

## Research experience

**Project Associate — BITS Pilani, K. K. Birla Goa Campus, India**  
*January 2024 – September 2025*

- Developed scalar LPCE–ALE finite-element solvers for aeroacoustics and hydroacoustics, extending 2D MATLAB implementations toward 3D C++ formulations.
- Investigated moving-boundary acoustic problems, including stationary and oscillating cylinder benchmarks.
- Developed dynamic mesh and C-based UDF workflows for morphing hydrofoils.
- Applied RANS and DDES methodologies to ship airwake simulations.

**Master’s research — Linköping University, Sweden**  
*2021*

- Investigated UAV aerodynamics using computational fluid dynamics and vortex lattice methods.

## Education

- **M.Sc. in Aeronautical Engineering** — Linköping University, Sweden (2021)
- **B.E. in Aeronautical Engineering** — MVJ College of Engineering, affiliated with Visvesvaraya Technological University, India (2016)

## Research and collaboration

I welcome discussions on computational and experimental fluid mechanics, solver development, turbulence, aerodynamics and aeroacoustics, as well as PhD and research-oriented engineering opportunities.

Connect with me on [LinkedIn](https://www.linkedin.com/in/kevinsswamy/) or explore my [GitHub repositories](https://github.com/swamykevin?tab=repositories).
