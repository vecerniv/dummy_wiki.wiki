To install the OpenHFDIB-RANS library, you need to meet the prequisites. Then, the installation consists of two simple steps: cloning and compiling the library.

## Prequisites
* OpenFOAM 8 built or installed according to the [OpenFOAM Foundation](https://openfoam.org/download/8-source/)
* (Optional) ParaView to visualize OpenFoam fields

## Cloning the repository
First, source your OpenFOAM 8 installation and confirm the output identifies your OpenFOAM 8 installation:
```
source path/to/OpenFOAM-8/etc/bashrc
echo "$WM_PROJECT $WM_PROJECT_VERSION"
```

Navigate to your folder of choice and run the git command:
```
git clone https://github.com/LucieKubickova/openHFDIBRANS.git
```
The library source code should now be located in `./openHFDIBRANS` folder.

## Compiling the library
To compile the library, make sure your OpenFOAM 8 installation is sourced:
```
echo "$WM_PROJECT $WM_PROJECT_VERSION"
```
Then, proceed into the source code folder:
```
cd openHFDIBRANS
```
and compile the library and solvers by running:
```
./Allwclean && ./Allwmake
```

If you run into any problems, feel free to open an [issue](https://github.com/LucieKubickova/openHFDIBRANS/issues).
