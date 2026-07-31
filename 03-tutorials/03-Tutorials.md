Here, we showcase the features of the library on select tutorial cases included in the project's repository.

| Tutorial | Location | Description | Link |
| :------- | :------- | :---------- | :--- |
| Backward-facing step | tutorials/backwardFacingStep | 2D case, lambda field, turbulence models, wall shear stress, ParaView visualization | [View](#2D-flow-past-a-cylinder) |
| Ahmed body? | tutorials/ahmed? | 3D case, turbulence models, force coefficients, ParaView visualization | [View](#some-3D-and-parallelization-example) |

## 2D flow over a backward-facing step
### Case description
![The backward-facing step domain diagram with measurements and boundaries](03-tutorials/bfs.png)

This tutorial showcases the case setup for a simple 2D flow where the fluid separates after encountering a sudden backstep. The diagram above details the domain measurements and boundary labels.

The blue area represents the $\lambda$ (lambda) field generated from an STL file. For detailed domain settings see `system/blockMeshDict`. For boundary conditions of every field see the `\0.org` folder and files therein.

### Important inputs
Below is the summary of important dictionary entries introduced by OpenHFDIB-RANS.

**HFDIBDEMDict:**
```cpp
surfaceThreshold    1e-4;
sdBasedLambda       true;
interfaceSpan       1.0;
saveIntInfo         false;

wallFunctions
{
    nut		nutkWallFunction;
    k       kLowReWallFunction;
    omega   omegaWallFunction;
    epsilon epsilonWallFunction;
}
```

**turbulenceProperties:**
```cpp
simulationType  HFDIBRAS;

HFDIBRAS
{
    HFDIBRASModel	    HFDIBKOmega;
    turbulence          on;
    printCoeffs         on;
    disGSurfaceType     setValue;
    disGBoundaryValue   1.0;
    kSurfaceType        switched;
    kBoundaryValue      1.0;
}
```

**fvSchemes:**
```cpp
HFDIBSchemes
{
    outerSchemes
    {
        U               outer quadratic;
        k               switched quadratic logarithmic;
    }

    innerSchemes
    {
        U               cellPointFace;
        nut             cellPointFace;
        k               cellPointFace;
        omega           cellPointFace;
        epsilon         cellPointFace;
    }
}
```

a table breaking down the important dictionaries, including the basic openfoam ones
a word about pregenerated lambda field

mby include dictionaries?

???include lambda generation in the library???

### Running the case
Allrun breakdown, mention wall shear stress utility

### Post-processing
some lambda magic in pv? might be unnecessary, but potentially good for new users and students

## Some 3D and parallelization example
