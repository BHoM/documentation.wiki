This page gives a more in-depth technical explanation about some diffing methods, and also serves as a guide for developers to build functionality on top of existing diffing code.

## How does the `IDiffing()` method works.

The how-to-use of the `IDiffing()` method is given [here](https://github.com/BHoM/documentation/wiki/Diffing:-tracking-changes-in-your-BHoM-objects#idiffing-method). Here we cover its internal logic.

### IDiffing: invoking toolkit-specific diffing methods

The IDiffing is designed to be a "universal" entry point for any kind of diffing. For this reason, it has an automated mechanism to call any Toolkit-specific diffing method that can be applied to the input objects. This is similar to the [_Extension Method discovery pattern_](https://github.com/BHoM/BHoM_Engine/blob/b7b03a0785fc21a7dea21680925a4f94c760ef77/Reflection_Engine/Compute/TryRunExtensionMethod.cs) that is often leveraged in many BHoM methods.

A Toolkit-specific Diffing method is defined as a method:
- whose name ends with `Diffing`;
- that has the following inputs:
  - a first `IEnumerable<object>` for the past objects;
  - a second `IEnumerable<object>` for the following objects; 
  - any number of optional parameters;
  - a final `DiffingConfig` parameter (that should default to `null`, and be auto initialised if null within the implementation).

Any method that respect these criteria is discovered during the assembly loading [thanks to this method](https://github.com/BHoM/BHoM_Engine/blob/main/Diffing_Engine/Query/AdaptersDiffingMethods.cs).

The IDiffing first looks for any Toolkit-specific diffing method that may exist for the input objects ([code here](https://github.com/BHoM/BHoM_Engine/blob/82c1276ecb10d3d773a6a8e28643787f742e6a43/Diffing_Engine/Compute/IDiffing.cs#L89-L120)). This is done by checking if there is a `IPersistentAdapterId` stored on the objects. If there is, the namespace to which that `IPersistentAdapterId` object belongs is taken as the source namespace to search for Toolkit-specific diffing methods. For example, if the input objects own a [`RevitIdentifier` fragment](https://github.com/BHoM/Revit_Toolkit/blob/a71d99fa93ab5fbad0c01ac14885e090c186ab91/Revit_oM/Parameters/RevitIdentifiers.cs#L29) (which implements `IPersistentAdapterId`), then the namespace `BH.oM.Adapters.Revit.Parameters` is taken. This namespace, which is an `.oM` one, is ["modified" to an `.Engine` one](https://github.com/BHoM/BHoM_Engine/blob/82c1276ecb10d3d773a6a8e28643787f742e6a43/Diffing_Engine/Compute/IDiffing.cs#L105), so the related Toolkit Engine is searched for a diffing method. If a match is found, the Toolkit-specific diffing method gets called (see e.g. [RevitDiffing()](https://github.com/BHoM/Revit_Toolkit/blob/main/Revit_Engine/Compute/RevitDiffing.cs)).

The IDiffing, like all diffing methods, relies on an **identifier** assigned to each object, which can be used to match objects, so it knows which to compare to which even across multiple versions of the objects. The identifer is assumed to remain always the same even if the object is modified. The identifier looked for is of type `IPersistentAdapterId`, searched in the object's Fragments; this is typically stored on objects when they are Pulled from an Adapter. 

![IDiffing](https://user-images.githubusercontent.com/6352844/146175658-ebf7eb2a-8e6a-4ed1-8de2-5700a7907c69.png)
