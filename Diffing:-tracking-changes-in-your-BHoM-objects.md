Diffing is the process of determining what changed between two sets of objects. 

Typically, the two sets of objects are two versions of the same thing (of a pulled Revit model, of a Structural Model that we want to Push to an Adapter, etc), in which case Diffing can effectively be used as a Version Control tool.

![image](https://user-images.githubusercontent.com/6352844/146008221-15ebcb4b-8b0c-410d-8dcb-ddf576664931.png)


The [Diffing_Engine](https://github.com/BHoM/BHoM_Engine/tree/main/Diffing_Engine) gives many ways to perform diffing on sets of objects. Let's see them.


## IDiffing method

The most universal method for diffing is the [`BH.Engine.Diffing.Compute.Diffing()` method](https://github.com/BHoM/BHoM_Engine/blob/main/Diffing_Engine/Compute/IDiffing.cs), also called `IDiffing`. 

This method can be found in any UI by simply looking for `diffing`:
![image](https://user-images.githubusercontent.com/6352844/146007504-68efd77b-2cf7-4448-95a8-cd43a0a0bab8.png)
![image](https://user-images.githubusercontent.com/6352844/146008541-427c9f36-e55f-453e-b84d-fd381ecd0b9a.png)


The method takes three inputs:
- `pastObject`: objects belonging to a past version, a version that precedes the `followingObjects`'s version.
- `followingObjects`: objects belonging to a following version, a version that was created after the `pastObject`'s version.
- `diffingConfig`: configurations for the diffing, where you can set your `ComparisonConfig` object, see below.

### `DiffingConfig` and `ComparisonConfig`

The `DiffingConfig` object allows you to specify options for the Diffing comparison. 

![image](https://user-images.githubusercontent.com/6352844/146012638-6a4ae5a4-2d2b-4380-bf9f-9c67913bf8c4.png)

- **`ComparisonConfig`** is the most important input, as it allows you to specify all the object comparison options; **see [its dedicated page](https://github.com/BHoM/documentation/wiki/Configuring-objects-comparison:-%60ComparisonConfig%60)**.
- `EnablePropertyDiffing`: optional, defaults to `true`. If disabled, Diffing does not checks all the property-level differences, running much faster but potentially ignoring important changes.
- `IncludedUnchangedObjects`: optional, defaults to `true`. When diffing large sets of objects, you may want to not include the objects that did not change in the diffing output, to save RAM.
- `AllowDuplicateIds`: optional, defaults to `false`. The diffing generally uses identifiers to track "who is who" and decide which objects to compare; in such operations, duplicates should never be allowed, but there could be edge cases where it is useful to keep them.






