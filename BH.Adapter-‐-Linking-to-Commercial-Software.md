**Important** - If you haven't read the general idea behind the design of the Adapter interface you can read about it [here](The-Adapter-Interface)

Otherwise you can follow the steps below to implement a BHoM_Adapter that will enable you to
Push and Pull using Create and Read objects in your chosen local software.

[A. Creating an Adapter using the BHoM_Adapter Template](BH.Adapter-%E2%80%90-Linking-to-Commercial-Software#a-creating-a-new-software-toolkit-with-the-template)

[B. Adding the Core Methods](BH.Adapter-%E2%80%90-Linking-to-Commercial-Software#b-implementing-the-core-methods)

Some details [here](The-Adapter-Cheat-Sheet#set-up-a-repo-without-using-the-template-not-recommended) on creating an Adapter without the template _(Not really recommended. Is a lot more painful!!)_

For more details on the theory and concepts behind the BHoM_Adapter go [here](BH.Adapter---Linking-to-Commercial-Software)

# A. Creating a new software toolkit with the template

1. Make sure you have cloned and built [BHoM](https://github.com/BHoM/BHoM), [BHoM_Engine](https://github.com/BHoM/BHoM_Engine) and [BHoM_Adapter](https://github.com/BHoM/BHoM_Adapter) from github. For guidance see [Using github](Using-Github) and [Using Visual Studio](Using-Visual-Studio)

1. Build the above toolkits in the order of BHoM, BHoM_Engine, BHoM_Adapter

1. Download the [BHoM Adapter Template](https://github.com/BHoM/documentation/blob/master/Templates/BHoM%20Adapter%20Template.zip)

1. Place the template zip-file in the Visual Studio templates folder. This is usually located at: C:\Users\ _USERNAME_ \Documents\Visual Studio _VERSION_ \Templates\ProjectTemplates

1. Create Repo for your software named _SoftwareName_ _Toolkit

1. Create a new project in Visual Studio and locate template file (example given for SAP2000):
[[/images/BHoM_Adapter template new Project.png]]

1. Once the template file has been found create a new project with the following parameters:
   1. Name: _SoftwareName_. Name of the software you are implementing an adapter for. 
   1. Location: Make sure to place the project in the same folder as your other repos. If you have already created a repo folder for your toolkit, placed in the same location as the other repos, choose that folder and untick "Create directory for solution".
   1. Solution name: _SoftwareName_ _Toolkit. Name of the software _Toolkit

1. A screen like this should now appear:
[[/images/BHoM_Adapter template created project.PNG]]

1. _The template currently create an extra folder that needs to be deleted. This will hopefully be fixed in future templates. In the meantime please follow the steps outlined below_:

   1.  Go to the folder of your solution and locate the folder named the _SoftwareName_. [[/images/Extra folder.PNG]]

   1. Take all the content inside this folder [[/images/Final corrected folderstructure.PNG]]

   1. Step back into Visual Studio and remove the two projects in the solution file: [[/images/Remove projects.PNG]]
   1. Re-add the two projects again from their new location: [[/images/Locate existing project.PNG]]

1. You can now test that all the above steps have worked by building the solution. If the projects the adapter is dependent on (BHoM, BHoM_Engine and BHoM_Adapter) has been built and the folder structure is correct, everything should build with no errors. If not, make sure all the steps above have been followed correctly.


Note: Step 1-4 only has to be done once per computer. After that, the template can be used to create any number of adapters.

-----------------------------------------------------------------------------------------------

# B. Implementing the core methods

The template creates the correct file names, class names and namespaces to be used for you. To get started there are four files to have a first look at:

### _SoftwareName_ Adapter.cs

Main file for the adapter class. Here you will have any applicable constructors (could be creating an adapter from a file name for example, or any other applicable). The will also be the place to store any com-object or similar if that exist in the softwares api as a local field.

### CRUD/Create.cs

Creation of any object should be done in this file. some methods to get you started for creating Bars have been added in the template. If any conversion of object from BHoM-type to _SoftwareName_Type can be done without any com-calls being made it is recomended to use the To_SoftwareNme_ to do the conversion, otherwhise it should be done here. Any comcalls sending objects to the software should be done from this file.

### CRUD/Read.cs

Main file for reading out objects from the software. Example methods in place for reading out bar as well as dependant properties. As for create, if conversion can be done without any com calls, it is best practice to do this the the _SoftwareName_ _Engine in the ToBHoM.cs file

### CRUD/NextId.cs

Contains a method for returning a free index that can be used in the creation process. Important method to implement to get pushing of dependant properties working correctly. Some more info given in the template. For example see: [GSA Next Index](https://github.com/BHoM/GSA_Toolkit/blob/master/GSA_Adapter/CRUD/NextIndex.cs) and _Add link to robot file_.


-----------------------------------------------------------------------------------------------------------

# X. Set up a repo without using the template (_NOT RECOMMENDED_)


## Set up a new visual studio solution
* The name of the visual studio **solution** and also the repository should be 'SoftwareName'_Toolkit. 
* For the general case this solution will contain one or two **projects**:
  * 'SoftwareName'_Adapter - Main project that will contain all methods for communication with the software.
  * 'SoftwareName'_Engine - Optional project to host helper methods not requiring any connection with the application. Could be thing as converters and queries to get out specific information required for the software.

## Content of the projects:

### Adapter project
The _Adapter project should have the following folder and file structure (Example from the GSA_Adapter):
[[/images/Filestructure GSA_Adapter.PNG]]

All files in this project should be part of a partial class called 'SoftwareName'Adapter. The main file .cs in the project called the same thing should be inheriting from the `BHoMAdapter`. The namespace used should be `BH.Adapter.'SoftwareName'` (Example from gsa adapter):

```
namespace BH.Adapter.GSA
{
    public partial class GSAAdapter : BHoMAdapter
    {
         //Basic code for the adapter constructor, local fields and properties in this file
    }
}

```
### Engine project

The engine project should follow the guidlines outlined here: [the Engine](BH.Engine-%E2%80%90-Create-New-Algorithms)

Namespace for this repo should be `BH.Engine.'SoftwareName'`

# Implementing the methods

## Core methods

The BHoMAdapter has two abstract method needed to be implemented by each adapter:
* Create
* Read

### Create

As the name suggests this is the method responsible for creating the objects in the software. The methods for creating objects should sit in the .cs file called Create in the CRUD folder and be part of the same partial class as the main adapter as well as under the same namespace:

```
namespace BH.Adapter.GSA
{
    public partial class GSAAdapter
    {
        protected override bool Create<T>(IEnumerable<T> objects, bool replaceAll = false)
    ...
    }
}

```
The create process generally consists of some conversion from BHoM to the object model of the specific software and a Com-call using the software's API.

If no com calls are necessary for the conversion, best practice is to do this conversion in the Engine project as extension methods called `ToSoftwareName` in the public static class convert.

If com calls are required for the conversion, the conversion should generally be done in a create method for the specific type.
 
See the [GSA_Toolkit](https://github.com/BHoM/GSA_Toolkit) for an example of the former and the [Robot_Toolkit](https://github.com/BHoM/Robot_Toolkit) for an example of the latter.

### Read

The read method is responsible for returning all objects of an specific type. The methods for reading objects should sit in the .cs file called Read in the CRUD folder and be part of the same partial class as the main adapter as well as under the same namespace:

```
namespace BH.Adapter.GSA
{
    public partial class GSAAdapter
    {
        protected override IEnumerable<IBHoMObject> Read(Type type, IList indices)

      ...
    }
}

```

The general implementation for this is to use the overrided read method as a dispatcher depending on the type that then calls the correct read method depending on the requested type. See [GSA_Toolkit](https://github.com/BHoM/GSA_Toolkit) and [Robot_Toolkit](https://github.com/BHoM/Robot_Toolkit) 

## Utilising the helper methods in the BHoMAdapter

A lot of functionality for Pushing as well as Pulling objects from a software has been implemented as helper methods in the BHoMAdapter base class. Some functionality implemented that can be utilised are:
* Merging objects deemed to be the same
* Merging incoming objects with objects already existing in the model
* Pushing of dependant objects
* Applying an software specific 'id' to the objects being pushed

To utilise these methods some additional methods will need to be implemented as well as some settings done. After all settings have been gone through one by one, some general code snippets that could be copied will be presented lower down this page.

### Pushing of dependant objects
An example of pushing of dependant objects would be pushing bars into an analysis package. To be able to create a bar one generally first need to create nodes as well as section properties. To get the BHoMAdapter to do this for you, one setting in the config needs to be set and one method needs to be implemented.

First the one need to set the config file (which is generally done in the constructor):

`Config.SeparateProperties = true;`

Then the following method needs to be implemented:

`protected override List<Type> DependencyTypes<T>()`

For the example case of the bar, where we want to first push nodes and section properties this could be implemented as (a slightly more general implementation for several types will be given lower down):

```
namespace BH.Adapter.GSA
{
    public partial class GSAAdapter 
    {
        /***************************************************/
        /**** BHoM Adapter Interface                    ****/
        /***************************************************/

        protected override List<Type> DependencyTypes<T>()
        {
            Type type = typeof(T);
            if(type = typeof(Bar)
                return new List<Type>(){typeof(ISectionProperty), typeof(Node)};
        }
    }
}

```

This code should sit in the .cs file called DependencyTypes and be placed under the Types folder. For an example file that will work for most structural adapters the following file from the gsa toolkit can be copied over:

[Dependecy Types GSA](https://github.com/BHoM/GSA_Toolkit/blob/master/GSA_Adapter/Types/DependencyTypes.cs)


### Merging of objects
The BHoMAdapter is if set up to do so, making use of [IEqualityComparers](https://msdn.microsoft.com/en-us/library/ms132151(v=vs.110).aspx) for merging of both incoming objects deemed the same as well as merging incoming objects with objects already in the model. Example of a couple of EqualityComparers have already been implemented:

* [Checking node proximity](https://github.com/BHoM/BHoM_Engine/blob/master/Structure_Engine/Objects/EqualityComparers/NodeDistanceComparer.cs)
* [Checking same name on objects](https://github.com/BHoM/BHoM_Engine/blob/master/BHoM_Engine/Objects/EqualityComparers/BHoMObjectNameComparer.cs)

To make use of these comparers and get the BHoMAdapter to merge for example nodes that are in the same position one need to make sure two settings in the Config are set:

```
            Config.MergeWithComparer = true;
            Config.ProcessInMemory = false;
```

On top of this You will need to override the method called `Comparer<T>()`. For the example of merging nodes based on the position an implementation of this method could look like:

```
namespace BH.Adapter.GSA
{
    public partial class GSAAdapter
    {
        /***************************************************/
        /**** BHoM Adapter Interface                    ****/
        /***************************************************/

        protected override IEqualityComparer<T> Comparer<T>()
        {
            Type type = typeof(T);
            if (type == typeof(Node))
                return (IEqualityComparer<T>)new BH.Engine.Structure.NodeDistanceComparer(3); //Create a node distance comparer checking down to 3 decimal places
            else
                return EqualityComparer<T>.Default;
            
        }
    }
}
```

This should sit in the .cs file called Comparer.cs under the folder Types. For an implementation of this that would work as a starting point for most structural adapters please see [this](https://github.com/BHoM/GSA_Toolkit/blob/master/GSA_Adapter/Types/Comparer.cs).

### Update objects
If merging has been implemented according to the above, the method called UpdateObejcts will be called for any objects deemed to already exist in the model. The standard implementation for this is to delete the existing ones and the create the new ones. If this does not work for the software you are implementing this method can be overridden.

### Applying software specific id
The adapter has a mechanism in place to apply an software specific Id to the objects being pushed. 
