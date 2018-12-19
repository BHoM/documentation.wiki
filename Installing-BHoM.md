# Installing BHoM
We recommend using the BHoM Installer for most typical situations. Grab one of the versions below and you're on your way.

* [Development Release: 2.0 NEED LINK](NEED LINK)
* [Latest Stable Release: 1.0 NEED LINK](NEED LINK)

Contributors, as well as those who need a special version of a toolkit, may need to compile the source code themselves. If this is you, follow the instructions below:

## Building BHoM from Source

1. Install Visual Studio Community Edition (for help with Visual Studio, see [[Using Visual Studio|Using-Visual-Studio]]))
2. Install Github Desktop (for help with Github, see [[Setting up GitHub|Setting-up-GitHub]]))
3. Using Github, clone the following repositories:
    * All of the following repos:
        * BHoM
        * BHoM_Engine
        * BHoM_Adapter
        * BHoM_UI
    * Any or all of the Toolkits, based on your needs.
    * At least one of the UIs below:
        * Dynamo_Toolkit
        * Grasshopper_Toolkit
        * Excel_Toolkit
4. Using Visual Studio, build the projects in the order listed above. The reference [[Using Visual Studio|Using-Visual-Studio]] has some useful tips on resolving compile errors.
