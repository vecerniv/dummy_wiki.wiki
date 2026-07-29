To install the OpenHFDIB-RANS library, you need to meet the prequisites. Then, the installation consists of two simple steps: the cloning and compiling the library.

## Prequisitese
* OpenFOAM 8 built or installed according to the [instructions](https://openfoam.org/download/8-source/)
* (Optional) ParaView to visualize OpenFoam fields

## Cloning the repository
First, source your OpenFOAM 8 installation and confirm the output identifies your OpenFOAM 8 installation:
```
source path/to/OpenFOAM-8/etc/bashrc
echo "$WM_PROJECT $WM_PROJECT_VERSION"
```

Navigate to your folder of choice and run the git command:
```
https://github.com/LucieKubickova/openHFDIBRANS.git
```
The library source code should now be located in `./openHFDIBRANS`.

## Compiling the library
