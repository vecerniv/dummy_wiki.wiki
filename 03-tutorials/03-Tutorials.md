Here, we showcase the features of the library on select tutorial cases included in the project's repository.

| Tutorial | Location | Description | Link |
| :------- | :------- | :---------- | :--- |
| Backward-facing step | tutorials/backwardFacingStep | 2D case, lambda field, turbulence models, wall shear stress, ParaView visualization | [View](#2D-flow-past-a-cylinder) |
| Ahmed body? | tutorials/ahmed? | 3D case, turbulence models, force coefficients, ParaView visualization | [View](#some-3D-and-parallelization-example) |

## 2D flow over a backward-facing step
### Case description
![The backward-facing step domain diagram with measurements and boundaries](03-tutorials/bfs.png)

This tutorials aims to showcase the case setup for a simple 2D flow, along with the use of some utilities and visualization in ParaView.

In this case, the flow separates after encountering a sudden backstep. The case domain is showns in the picture above, providing measurements and wall labels. For further domain settings see `system/blockMeshDict`. For boundary conditions of every field see the `\0.org` folder and files therein.

### Important inputs
a table breaking down the important dictionaries, including the basic openfoam ones
a word about pregenerated lambda field

mby include dictionaries?

???include lambda generation in the library???

### Running the case
Allrun breakdown, mention wall shear stress utility

### Post-processing
some lambda magic in pv? might be unnecessary, but potentially good for new users and students

## Some 3D and parallelization example
