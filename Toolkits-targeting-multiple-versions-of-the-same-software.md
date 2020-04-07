It might happen that a Toolkit targeting a specific software will have to reference different assemblies for different versions of the software. 

For example, this happens for ETABS_Toolkit. 

In ETABS, the various versions of the software have not only different assemblies for its API, but the assemblies have also different names. For example: ETABS version 2016 has an API assembly named ETABS2016.dll; ETABS version 2017 has one named ETABSv17.dll.

For this reason, it's important to set the Build Configuration of the solution in a manner that allows the needed flexibility and maintains scalability.

For the sake of semplicity we will refer to this as **"versioning"** in this wiki page.

## Guidelines
### Limit the versioning to the VS Projects that need it

For example, ETABS_Toolkit needs to reference the software API (and therefore different versions of it) only in the project ETABS_Adapter.

This means that the other projects of the toolkit, namely ETABS_Engine and ETABS_oM, can avoid the problem altogether. No action should be taken on them.

### If only one VS Project needs versioning, make sure the others projects' _Build configuration_ target the _base_ build.
![image](https://user-images.githubusercontent.com/6352844/78662696-ca3cdc80-78c8-11ea-867b-685d6b3a93a9.png)

### Make sure builds are having clear separate assembly name
Add instruction for how to modify proj files

### Test all builds are coming out correctly

### Make sure the a Build config is added to the installer if you want it distributed
