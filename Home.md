# NSF StormSPEED

**NSF StormSPEED**, the *Storm-resolving SPEctral Element Dycore* for CESM3, lays the groundwork for
future-generation, cloud-permitting community modeling with the Community Earth System Model (CESM). The
project team from the University of Michigan (UM), Texas A&M University (TAMU) and the NSF National Center for
Atmospheric Research (NSF NCAR), in collaboration with the U.S. Department of Energy's Sandia National
Laboratories and the EarthWorks project, will

1. integrate existing nonhydrostatic (NH) versions of the Spectral Element (SE) dynamical core into CESM's
   Community Atmosphere Model (CAM) to enable cloud-permitting coupled Earth system simulations;
2. advance CESM's readiness for the newest high-performance computing architectures with accelerators such as
   Graphical Processing Units (GPUs); and
3. test and demonstrate CESM's new scientific capabilities with CAM-SE-NH via a model hierarchy and selected
   scientific exemplars.

More about the project, its team, science and events: **[NSF StormSPEED project website](https://sites.google.com/umich.edu/nsf-stormspeed)**.

## About this wiki

This wiki is the technical companion to the project website, for people who use and develop the StormSPEED
code ([NCAR/StormSPEED](https://github.com/NCAR/StormSPEED), branch `stormspeed`). StormSPEED is CAM with the
nonhydrostatic SE dynamical cores of the Department of Energy's E3SM model (HOMME): `theta-l` (Fortran) and
`theta-l_kokkos` (C++/Kokkos, for CPUs and GPUs), connected to CAM through `src/dynamics/senh`.

| Page | What it covers |
|---|---|
| [[Quick Start]] | Download the code, create, set up, build and run a case on Derecho, Casper and Izumi; GPU runs |
| [[Supported Machines and Compilers]] | Where StormSPEED is tested, with which compilers, and known limitations |
| [[StormSPEED SE Workflows]] | Pull requests, regression testing, ChangeLog, merging and tagging |
| [[Tag Notes]] | What each StormSPEED tag changed |
| [[Forks and Externals]] | StormSPEED's forks of ccs_config, CTSM and E3SM, and how to update them |
| [[Known Issues and Troubleshooting]] | Open problems and their workarounds; common error messages |
| [[Grids and Topography]] | Grid and topography notes for the SE-NH grids |
| [[Roadmap]] | Current priorities |

CAM's own documentation: [CAM wiki](https://github.com/ESCOMP/CAM/wiki), [CAM SE Workflows](https://github.com/ESCOMP/CAM/wiki/CAM-SE-Workflows).

## Acknowledgments

This work is funded by the U.S. National Science Foundation award 2332468, "Collaborative Research: Enabling
Cloud-Permitting and Coupled Climate Modeling via Nonhydrostatic Extensions of the CESM Spectral Element
Dynamical Core". We would like to acknowledge high-performance computing support from the Derecho system
(doi:10.5065/qx9a-pg09) and Casper system (https://ncar.pub/casper) provided by the NSF National Center for
Atmospheric Research (NCAR), sponsored by the National Science Foundation. The nonhydrostatic Spectral Element
dynamical core was developed by the U.S. Department of Energy's Energy Exascale Earth System Model (E3SM) project.
