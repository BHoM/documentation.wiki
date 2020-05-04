## Summary

**Severity** - Fail

**Check method** - [Here](https://github.com/BHoM/Test_Toolkit/blob/master/CodeComplianceTest_Engine/Compute/CheckReferences.cs)

## Details

### References

In order to aid people working on BHoM repositories across multiple platforms, and to avoid conflict between BHoM DLLs, project references to other BHoM repositories (for example, the `Environment_oM` from BHoM itself, or the `Environment_Engine` from BHoM_Engine) need to be set to a certain path.

This path will vary based on the repository which stores the code that provides the DLL, but the reference path should be set to the `Build` folder of the repository that houses the DLL. This ensures that your project will always be using the latest build of the DLL, and not accidentally referencing an outdated version which may make your project incompatible with the `master` of the DLL.

Typically, the project reference should look something like this:

`../../REPO/Build/TheDLL.dll`

For example, if we want to reference `Environment_oM` from BHoM, our project reference should look like:

`../../BHoM/Build/Environment_oM.dll`

If the project reference is set to a copy of the `Environment_oM` DLL from another location, there is a risk that the DLL will be out of date to the `master` and you could therefore be building on top of an out of date framework.

If the project reference is not set to the example above, then this check will highlight that, and provide a suggestion of where it thinks the DLL should be coming from.

If your repository depends on another toolkit, for example the `TriangleNet_Toolkit`, then you would replace `REPO` in the example above to be `TriangleNet_Toolkit` like this:

`../../TriangleNet_Toolkit/Build/TriangleNet_Engine.dll`

References to DLLs within your own solution file should be made as Project References, rather than as DLL references.

### Copy Local

In order to prevent duplicate DLLs, some of which may be out of date, being placed in your repositories `Build` folder, and risk ending up in your Assesmblies folder run building `BHoM_UI`, the `copy local` property for all BHoM references should be set to `false`.

This check will also ensure this and flag any DLLs which do not have their `copy local` property set to `false`.

### Build Folder

In order to facilitate the above, a projects output folder should be set to `..\Build\` to put all DLLs from your solution file in the correct folder. The `Build` folder is where the BHoM_UI looks to take DLLs for the install process when building locally.

This check will ensure that all build configurations (including Debug and Release) have their output folder path set to `..\Build\` and flag any instances where this is not correct.