Here, we showcase the features of the library on select tutorial cases included in the project's repository.

| Tutorial | Location | Description | Link |
| :------- | :------- | :---------- | :--- |
| Backward-facing step | tutorials/backwardFacingStep | 2D verification case, lambda field generation, turbulence models, wall shear stress | [View](#2D-flow-over-a-backward-facing-step) |
| Ahmed body? | tutorials/ahmedBody? | 3D aerodynamics, parallel decomposition, turbulence models, force coefficients | [View](#some-3D-and-parallelization-example) |

## 2D flow over a backward-facing step
### Case description
![The backward-facing step domain diagram with measurements and boundaries](03-tutorials/bfs.png)

This tutorial introduces the case setup for a 2D separated flow over a backstep. The diagram above details the domain measurements and patch labels.

The blue area represents the $\lambda$ (lambda) field generated from an STL file. For detailed domain settings see `system/blockMeshDict`. For boundary conditions of every field see the `0.org/` folder and files therein.

### Important inputs
Below is the summary of important dictionary entries introduced by OpenHFDIB-RANS. For detailed explanations of individual parameters, please refer to the [user guide](#02-user-guide).

| Input | Description |
| :---- | :---------- |
| `constant/HFDIBDEMDict` | Configures the general OpenHFDIB-RANS behaviour. |
| `constant/turbulenceProperties` | Configures the flow regime and turbulence model. |
| `system/fvSchemes` | Configures the discretization schemes. Mind the terms in *gradSchemes* and *divSchemes*. |
| `system/fvSolution` | Configures the solver settings. |
| `system/controlDict` | General simulation settings. Set the application to *simpleHFDIBRANSFoam*. |
| `0.org/` | Configure the initial and boundary conditions for various fields. Add a `lambda` field file here to represent the immersed body. |

<!-- a word about pregenerated lambda field -->
The lambda field defines the presence of the immersed boundary in the computational domain. The field can be generated from an STL surface geometry. To do so, place the desired STL file into `constant/triSurface` and run the lambda generation utility:
```bash
someLambdaGenUtility???
```

include lambda generation in the library?

### Running the case
You can run the tutorial case by calling:
```bash
./Allrun
```

The `Allrun` script contains the following:
```bash
#!/bin/bash
# Set OpenFOAM environment
. $WM_PROJECT_DIR/bin/tools/RunFunctions

# Clear old initial conditions
rm -rf 0

# Create base mesh
runApplication blockMesh

# Copy initial conditions
mkdir -p 0
cp -rf 0.org/* 0

# Create files for postprocessing
paraFoam -touch

# Get the solver application
application=`getApplication`

# Run the application
runApplication $application

# Calculate the wall shear stress
runApplication calculateWallShearStress
```

### Post-processing
some lambda showcase in pv?

## Some 3D and parallelization example
