WIDE AND SHORT PIC HERE

OpenHFDIB-RANS is an OpenFOAM solver based on the hybrid fictitious domain-immersed boundary (HFDIB) method, specifically extended for Reynolds-averaged simulations (RAS) with wall functions at the immersed boundaries.

Simulating turbulent flows around highly complex or moving geometries often creates a computational bottleneck due to the need for dynamic remeshing. This solver utilizes the immersed boundary method (IBM) to represent solid bodies through localized force terms on a fixed, simple grid. This approach is highly advantageous for optimization tasks, allowing for rapid geometry variations without mesh adaptation. Because coupling IBM with turbulence models requires careful treatment of the boundary layer, OpenHFDIB-RANS implements dedicated wall modeling to maintain physical accuracy near immersed surfaces.

The initial HFDIB implementation stems from the work of [Federicco Municchi](https://github.com/fmuni/openHFDIB). The code was further modified and used in [OpenHFDIB-DEM](https://github.com/techMathGroup/openHFDIB-DEM), which served as the basis of this solver.

## Requirements
OpenHFDIB-RANS requires [OpenFOAM 8](https://openfoam.org/release/8/) installed on your machine. See the [installation guide](01-Installation) for further details regarding the setup of this library, the [theoretical background](02-Theoretical-background) for basic theoretical concepts and the [user guide](03-User-guide) and [tutorials](04-Tutorials) chapters for detailed description of the library usage.

## Citation
L. Kubíčková and M. Isoz.: On Reynolds-Averaged Turbulence Modeling with Immersed Boundary Method. In Proceedings of Topical Problems of Fluid Mechanics 2023, Prague, 2023, Edited by David Šimurda and Tomáš Bodnár, pp. 104–111., DOI: https://doi.org/10.14311/TPFM.2023.015

## License
have lucka specify the license, prob same as hfdib-dem, would be best to add it to repo aswell
