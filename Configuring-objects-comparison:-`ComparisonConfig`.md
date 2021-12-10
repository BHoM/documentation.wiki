# The `comparisonConfig`: options for comparing objects

As seen in the Diffing and the [`Hash()`](https://github.com/BHoM/documentation/wiki/Hash:-an-object's-identity) wiki pages, the real power of object comparison is given by the options that you have when performing it. For this reason, we expose options to customise these operations in `comparisonConfig` objects. 

Here is an example of the ComparisonConfig object seen from Grasshopper:

![2021-12-09 16_07_51-Grasshopper - ComparisonConfig versioning check_](https://user-images.githubusercontent.com/6352844/145563306-e3415a33-3e42-41fb-8054-614dfd61eab1.png)



There are also "Toolkit-specific" `comparisonConfig` objects that extend the available options when dealing with certain objects, for example Revit's [`RevitComparisonConfig`](https://github.com/BHoM/Revit_Toolkit/blob/main/Revit_oM/Config/RevitComparisonConfig.cs) gives further options when dealing with Revit objects. More details on it in its dedicated page.

> ### Note for developers
> The "default" [`comparisonConfig` object](https://github.com/BHoM/BHoM/blob/main/BHoM/ComparisonConfig.cs) inherits from the [`BaseComparisonConfig` abstract class](https://github.com/BHoM/BHoM/blob/main/BHoM/BaseComparisonConfig.cs), which defines all the "basic" options. This abstract class can be extended by the "Toolkit-specific" `comparisonConfig`s, so you can include additional options to deal with certain objects in your Toolkit, of which [`RevitComparisonConfig`](https://github.com/BHoM/Revit_Toolkit/blob/main/Revit_oM/Config/RevitComparisonConfig.cs) is an example.  
> If you implement your own Toolkit-specific `comparisonConfig` object, you will need to implement the functions that deal with it too, which are a  toolkit-specific `Diffing()` method ([example in Revit](https://github.com/BHoM/Revit_Toolkit/blob/main/Revit_Engine/Compute/RevitDiffing.cs)) and a toolkit-specific `HashString()` method ([example in Revit](https://github.com/BHoM/Revit_Toolkit/blob/main/Revit_Engine/Query/HashString.cs)). More details on this later.

# Description of the `comparisonConfig` options

Let's see the `comparisonConfig` options in detail.  

Many of the following examples use the [`Bar` class](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) as a reference object.


## PropertyExceptions

You can specify one or more names of properties that you want to _ignore_ (not consider, take as exceptions) when comparing objects. 
This allows to ignore properties and also sub-properties (i.e., properties of properties) of any object.
This also supports `*` wildcard within property names, so you can match multiple properties.  
You can specify either the simple name of the property (e.g. `StartNode`), or the FullName of the property (e.g. `BH.oM.Structure.Elements.Bar.StartNode`) if you want to be more precise and avoid confusion in case you have properties/sub-properties with the same name.

To clarify the above, here are examples using the [`Bar` class](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) as a reference: 

### Property name VS Property Full Name - examples
- Specifying the property name `StartNode` would ignore the `StartNode` property. It follows that any sub-property of `StartNode` is also ignored.
- Specifying the property **Full Name** `BH.oM.Structure.Element.Bar.StartNode` would achieve the same result of the previous bullet point if your target object is a [`Bar`](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71), but it is more _precise_ and safe.  
  If for example you are using this `comparisonConfig` setting while Diffing, and your input objects are not only [`Bar`s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) but also [`GraphLink`s](https://github.com/BHoM/BHoM/blob/main/Data_oM/Collections/GraphLink.cs), both those classes own a `StartNode` property, and you risk ignoring both unintentionally if you only specify the property name `StartNode` in the `PropertyExceptions`.  
  Specifying the property full name is safer.


### Sub-properties examples
- Specifying `StartNode.Position`, would ignore any change in the [`Position` property of the start Node](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Node.cs#L40), but [all the other properties of `StartNode`](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Node.cs#L42-L46) would still be considered.
- Specifying `StartNode.Position.X`, would ignore any change in the [`X` property of the start Node's Position property](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Geometry_oM/Vector/Point.cs#L37), but [all the other properties of `StartNode.Position`](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Geometry_oM/Vector/Point.cs#L39-L43) would still be considered.


### Wildcard examples

You can specify `*` wildcards within property names, so you can match multiple properties with a single text.
  
- Specifying `BH.oM.Structure.Elements.Bar.*.Position.Y` would match:
  - `BH.oM.Structure.Elements.Bar.StartNode.Position.Y`
  - `BH.oM.Structure.Elements.Bar.EndNode.Position.Y`

  so if this is specified in the `PropertyExceptions`, those 2 properties will be ignored.

- Specifying `BH.oM.Structure.Elements.Bar.*.Y` would match:
  - `BH.oM.Structure.Elements.Bar.StartNode.Position.Y`
  - `BH.oM.Structure.Elements.Bar.EndNode.Position.Y`
  - `BH.oM.Structure.Elements.Bar.StartNode.Orientation.Y`
  - `BH.oM.Structure.Elements.Bar.EndNode.Orientation.Y`  

  so if this is specified in the `PropertyExceptions`, those 4 properties will be ignored.

- Again, you can specify only the name instead of the Full Name to obtain the same result, i.e. `*.Position.Y` would achieve the same result as `BH.oM.Structure.Elements.Bar.*.Position.Y` when the input objects are only [`Bar`s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71), but you incur in the same risks illustrated above if your input objects are of different types (see [property name VS property Full Name](https://github.com/BHoM/documentation/wiki/Configuring-objects-comparison%3A-%60ComparisonConfig%60/#property-name-vs-property-full-name---examples)).

- You can add as many `*` wildcards as you wish, which is especially handy when you have input objects of different types. Specifying `BH.oM.Structure.*.Start*.*Y` with both [`Bar`s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) and [`BarRelease`s](https://github.com/BHoM/BHoM/blob/main/Structure_oM/Constraints/BarRelease.cs) input objects would match all of the following properties:
  - `BH.oM.Structure.Elements.Bar.StartNode.Position.Y`
  - `BH.oM.Structure.Elements.Bar.StartNode.Orientation.Y`
  - `BH.oM.Structure.Elements.Bar.StartNode.Offset.Start.Y`
  - `BH.oM.Structure.Constraints.BarRelease.StartRelease.TranslationalStiffnessY`
  - `BH.oM.Structure.Constraints.BarRelease.StartRelease.RotationalStiffnessY`
  - `BH.oM.Structure.Constraints.BarRelease.StartRelease.TranslationY`
  - `BH.oM.Structure.Constraints.BarRelease.StartRelease.RotationY`

  so if this is specified in the `PropertyExceptions`, and both [`Bar`s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) and [`BarRelease`s](https://github.com/BHoM/BHoM/blob/main/Structure_oM/Constraints/BarRelease.cs) are in the input objects, all those 7 properties will be ignored.  
If instead you only had `Bar`s in the input objects, the `BH.oM.Structure.*.Start*.*Y` would only match the first 3 properties in the list above.

## Properties to Consider

The `PropertiesToConsider` input allows you to add property names that should be considered in the comparison.  

If you add a property name in this field, only the value held in that property will be considered. 

If the property name that you specified is not found on the object, then no properties will be considered. Therefore, make sure you input property names that exist on the object.

Like for the `PropertyExceptions` option, you can specify the property names as just the Name (e.g. `StartNode`), as a Full Name (e.g. `BH.oM.Structure.Elements.Bar.StartNode`) and/or using wildcards (e.g. `BH.oM.Structure.Elements.*.StartNode`) to get different matching results. See the [section on `PropertyExceptions`](#propertyexceptions) for more details on Full Names and using wildcards.

> ### Note: Hash performance when using `PropertiesToConsider`
>
> Using `PropertiesToConsider` can be a resource-intensive operation **when calculating an object's Hash** (Diffing instead is only slightly affected). To speed up the Hash computation:
> - use only property Full Names as an input to `PropertiesToConsider`;
> - do not use Wildcards in `PropertiesToConsider`;
> - limit the amount of property names in `PropertiesToConsider`.
> 
> Technical explanation in the details below.
> 
> <details>
> 
> The Hash of an object is calculated by recursively navigating all properties of the object and taking their value. If you specify some `PropertiesToConsider`, the property value is only considered if its name matches a property name in there. Then, the recursion continues, and if the current property has some sub-property, the algorithm checks the sub-property, and so on. When checking a certain property, the algorithm doesn't know the names of all its sub-properties until it gets there. 
> 
> If the property names include Wildcards or are not specified as Full Names, there can be situations where some nested sub-property needs to be considered, but then its parent's siblings must be ignored. When computing the `Hash()`, we are traversing the property tree of the object, but we do not know all the properties during the traversal. For example, say that your input object is a `Bar`, and you want to consider exclusively properties that match `*.Name`. The situation is:
> 
> ![image](https://user-images.githubusercontent.com/6352844/141302351-fb36b4a7-69f9-45da-af92-f56be3926298.png)
> 
> One way of solving this could be to "consider" all the properties of the object while doing the Hash, and, at the end, cull away those that do not match any `PropertiesToConsider`. This basically is like saying that we build our knowledge of the object while computing its Hash. However, this can be wasteful for two reasons:
> - speed: many other operations may be done to the object values being considered when computing the Hash (e.g. numerical approximations);
> - space: we would need to store in RAM many values that we may never use.
> 
> For this reason, we instead build the knowledge of the property tree before computing the hash; in other words, we traverse the entire object once and look at the property names, and get the "consequent" PropertiesToConsider, i.e. all the properties of the object that match your wildcard or partial property name, _translated to their Full Name form_. By using Full Names, it the becomes easy for the Hash algorithm to consider or not a property: just check if the property full name matches any of the `PropertiesToConsider`.
> 
> The cost of this can be cut by specifying Full Names instead of just the name (i.e. `BH.oM.Structure.Elements.Bar.StartNode` instead of `StartNode`) and avoiding wildcards `*` when using `PropertiesToConsider`.
> 
> </details>


## CustomDataKeysExceptions

This works similarly to [`PropertyExceptions`](#PropertyExceptions), but is used only for BHoMObjects [CustomData dictionary](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/BHoM/BHoMObject.cs#L42) keys. 

Setting a key name in `CustomDataKeysExceptions` means that if that key is found on in the CustomData dictionary of an object, it will not be considered.

This option does not support wildcard, unlike `PropertyExceptions`.

## CustomDataKeysToConsider

Setting a key name in `CustomDataKeysToConsider` means that only that dictionary key will be considered amongst any BHoMObject's CustomData. If no matching CustomData key is found on the object, no CustomData entry will be considered.

This option does not support wildcard.

## TypeExceptions

You can input any Type here. Any object or property of corresponding types will not be considered.

## NamespaceExceptions

You can input the name of any namespace here. An example of a namespace is `BH.oM.Structure.Elements`.

Any object or property that belong to the corresponding namespace will not be considered.

This option does not support wildcard.

## MaxNesting

This option limits the depth of property discovery when computing Diffing or an object's Hash.

Properties whose **Nesting Level** is equal to or larger than `MaxNesting` will not be considered.

> ### Property Nesting Level definition
> The nesting level of a property defines how deep we are in the object property tree.  
> For example:
> - a [`Bar`'s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) `StartNode` property is at Nesting Level 1 (it is also called a  "top-level" property of the object)
> - a [`Bar`'s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) `StartNode.Position` property is at Nesting Level 2, because `Position` is a sub-property of `StartNode`.

Top-level properties are at level 1. Setting `MaxNesting` to 1 will make the Hash or Diffing consider only top-level properties. Setting `MaxNesting` to 0 will disregard any object property (only the class name will end up in the Hash, and Diffing will not find any differences).

This option is better used as a safety measure to avoid excessive computation time when diffing or computing the hash for objects that may occasionally have one or more deeply nested properties of which we do not care about.

## MaxPropertyDifferences

When Diffing, this indicates the maximum number of Property Differences that will be collected and returned. This setting does not affect the Hash calculation (in fact, this option should be moved in [DiffingConfig](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Diffing_oM/DiffingConfig.cs#L34-L55) instead). 

You can not control what properties are returned and what remain excluded due to this numeric limit. Hence, this option is better used as a safety measure to avoid excessive computation time when:
- we care about finding different objects, but do not care about what properties did change between them, although a better and faster option for this would be to use [`DiffingConfig.EnablePropertyDiffing`](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Diffing_oM/DiffingConfig.cs#L43-L46) set to `false`;
- we are okay with finding only the first n differences between objects, whatever those may be.

## NumericTolerance

This option sets the Numeric tolerance applied when considering any numerical property of objects.
For example, a [`Bar`'s](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/Structure_oM/Elements/Bar.cs#L39-L71) `StartNode.Position.X` property is a numerical property.

When a numerical property is encountered, the function [`BH.Engine.Base.RoundWithTolerance()`](https://github.com/BHoM/BHoM_Engine/blob/main/BHoM_Engine/Query/RoundWithTolerance.cs) is applied to its value, which becomes approximated with the given `NumericTolerance`.

Therefore, when Hashing, the property's approximate value will be recorded in the Hash. When Diffing, the property approximate value will be used for the comparison.


> ### `RoundWithTolerance()` details
> 
> The function [`BH.Engine.Base.RoundWithTolerance`](https://github.com/BHoM/BHoM_Engine/blob/main/BHoM_Engine/Query/RoundWithTolerance.cs) will approximate the input value with the given tolerance, which is done by rounding (to floor) to the nearest tolerance multiplier.
> 
> Some examples of `RoundWithTolerance()` are:
> 
> | Input number | Input Tolerance | Result (approximated number) |
> |--------------|-----------------|------------------------------|
> | 12           | 20              | 0                            |
> | 121          | 2               | 120                          |
> | 1.2345       | 1.1             | 1.1                          |
> | 0.014        | 0.01            | 0.01                         |
> | 0.014        | 0.02            | 0                            |


## PropertyNumericTolerance

This option applies a given `NumericTolerance` to a specific property name.

In order to use it, you have to create a [`NamedNumericTolerance` object](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/BHoM/NamedNumericTolerance.cs#L27-L40), that is an object on which you will set:
- the `Name` of the property you want to target; this supports `*` wildcard usage;
- the `Tolerance` that you want to apply to the given property.

The approximation will work exactly as per the [`NumericTolerance`](#NumericTolerance) option, only it will target exclusively the properties with the name specified in the [`NamedNumericTolerance`s object](https://github.com/BHoM/BHoM/blob/afb17a5a206da0747f671bca286c368d37f498b2/BHoM/NamedNumericTolerance.cs#L27-L40) input.

The `Name` field supports wildcard usage. Some examples:
- `BH.oM.Geometry.Vector`: applies the corresponding tolerance to all numerical properties of Vectors, i.e. X, Y, Z
- `BH.oM.Structure.Elements.*.Position`: applies the corresponding tolerance to all numerical properties of properties named `Position` under any Structural Element, e.g. `Bar.Position.X`, `Bar.Position.Y`, `Bar.Position.Z` and at the same time also `Node.Position.X`, `Node.Position.Y,` `Node.Position.Z`.

## SignificantFigures




, applied to all numerical properties. Defaults to double.MinValue: no rounding applied." +
            "\nApplies rounding for numbers smaller than this." +
            "\nYou can override on a per-property basis by using `PropertyNumericTolerances`." +
            "\nIf conflicting values/multiple matches are found among the Configurations on numerical precision, the largest approximation among all (least precise number) is registered.






```cs
[Description("Any corresponding namespace is ignored. E.g. `BH.oM.Structure`.")]
public virtual List<string> NamespaceExceptions { get; set; } = new List<string>();

[Description("Any corresponding type is ignored. E.g. `typeof(Guid)`.")]
public virtual List<Type> TypeExceptions { get; set; } = new List<Type>();

[Description("Keys of the BHoMObjects' CustomData dictionary that should be exclusively included. Adding keys to this List will exclude any key that is not in this List. I.e. for every object, if it has CustomData keys present in this List, we then exclude any other CustomData key found in it.")]
public virtual List<string> CustomdataKeysToInclude { get; set; } = new List<string>() { };

[Description("Keys of the BHoMObjects' CustomData dictionary that should be ignored.\nBy default it includes `RenderMesh`.")]
public virtual List<string> CustomdataKeysExceptions { get; set; } = new List<string>() { "RenderMesh" };


[Description("If any property is nested into the object over that level, it is ignored. Useful to limit the runtime." +
	"Defaults to unlimited.")]
public virtual int MaxNesting { get; set; } = int.MaxValue;

[Description("Sets the maximum number of property differences to be determined before stopping. Useful to limit the runtime." +
	"Defaults to unlimited.")]
public virtual int MaxPropertyDifferences { get; set; } = int.MaxValue;

[Description("Numeric tolerance for property values, applied to all numerical properties. Defaults to double.MinValue: no rounding applied." +
	"\nApplies rounding for numbers smaller than this." +
	"\nYou can override on a per-property basis by using `PropertyNumericTolerances`." +
	"\nIf conflicting values/multiple matches are found among the Configurations on numerical precision, the largest approximation among all (least precise number) is registered.")]
public virtual double NumericTolerance { get; set; } = double.MinValue;

[Description("Number of significant figures allowed for numerical data." +
	"\nDefaults to `int.MaxValue`: no approximation applied." +
	"\nYou can override on a per-property basis by using `PropertySignificantDigits`." +
	"\nIf conflicting values/multiple matches are found among the Configurations on numerical precision, the largest approximation among all (least precise number) is registered.")]
public virtual int SignificantFigures { get; set; } = int.MaxValue;

[Description("Tolerance used for individual properties. When computing Hash or the property Diffing, if the analysed property name is found in this collection, the corresponding tolerance is applied." +
	"\nSupports * wildcard in the property name matching. E.g. `StartNode.Point.*, 2`." +
	"\nIf a match is found, this take precedence over the global `NumericTolerance`." +
	"\nIf conflicting values/multiple matches are found among the Configurations on numerical precision, the largest approximation among all (least precise number) is registered.")]
public virtual HashSet<NamedNumericTolerance> PropertyNumericTolerances { get; set; } = new HashSet<NamedNumericTolerance>();

[Description("Number of significant figures allowed for numerical data on a per-property base. " +
	 "\nSupports * wildcard in the property name matching. E.g. `StartNode.Point.*, 2`." +
	 "\nIf a match is found, this take precedence over the global `SignificantFigures`." +
	 "\nIf conflicting values/multiple matches are found among the Configurations on numerical precision, the largest approximation among all (least precise number) is registered.")]
public virtual HashSet<NamedSignificantFigures> PropertySignificantFigures { get; set; } = new HashSet<NamedSignificantFigures>();
```
