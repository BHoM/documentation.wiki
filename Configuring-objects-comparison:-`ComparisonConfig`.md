# The `comparisonConfig`: options for comparing objects

As seen in the Diffing and the [`Hash()`](https://github.com/BHoM/documentation/wiki/Hash:-an-object's-identity) wiki pages, the real power of object comparison is given by the options that you have when performing it. For this reason, we expose options to customise these operations in `comparisonConfig` objects. 

Here is an example of the ComparisonConfig object seen from Grasshopper:

![image](https://user-images.githubusercontent.com/6352844/145397637-4d01d7ae-f021-4890-b901-fb9ba0281925.png)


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





If any name is specified here, only properties corresponding to that name will be considered in the hash." +
   "\nE.g. For BH.oM.Structure.Elements.Bar, specifying `StartNode` will only check if that property is different." +
   "\nYou can List specify sub-properties or partial paths, e.g. `StartNode.Name` or `*.Name`.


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
