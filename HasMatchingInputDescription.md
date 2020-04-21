## Summary

**Severity** - Warning

**Check method** - [Here](https://github.com/BHoM/Test_Toolkit/blob/master/CodeComplianceTest_Engine/Query/Checks/HasMatchingInputDescription.cs)

## Details

The `HasMatchingInputDescription` check ensures that an input parameter has a matching `Input` attribute explaining what the input is required for users.

You can add a `Input` attribute with the following syntax sitting above the method:

`[Input("variableName", "Your description here")]`

If you have not used any attributes in your file previously, you may need to add the following using:

`using BH.oM.Reflection.Attributes;`

You may also need to add a reference to the `Reflection_oM` to your project if you have not previously used it.