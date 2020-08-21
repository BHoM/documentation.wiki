# Object name change and associated custom create method
In the Audience_oM I want to change the object name for `ProfileParameters` to `TierProfileParameters`. There are two `Create` methods that will also need to be upgraded. This page describes the steps to achieve that.
## First I am going to set up some files and data to help with the process
1. Capture the JSON string of the object to change as described [here](https://github.com/BHoM/documentation/wiki/How-to-check-your-versioned-changes-are-working-%3F)
1. Set up a simple file with the auto generated object create method component and related methods that the changes will impact:
    ![Annotation 2020-08-21 121114](https://user-images.githubusercontent.com/6618854/90884388-8a721f80-e3a7-11ea-9df9-0e3c33255643.jpg)
1. Use the `VersioningKey` component to get the string that will later be used for the the `PreviousVersion` Attribute that I will add to the affected methods.
1. Change the object name and the file name for this object.
1. In the Engine and oM projects replace all instances of the old name with the new name.
    ![Annotation 2020-08-21 115657](https://user-images.githubusercontent.com/6618854/90883301-73cac900-e3a5-11ea-9c3c-b41faa674f8b.jpg)
    I'm using find and replace for the renaming - care should be taken here
1. Check the project builds.
1. Create and add the versioning JSON file to the project. See [here](#decentralisation-of-the-upgrade-information) for the content of an empty `Versioning_XX.json` file.
1. Add the key value pairs to describe the ToNew and ToOld upgrade / downgrade.
    

