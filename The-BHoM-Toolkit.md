◀️ Previous read: _[The Adapter Actions](https://github.com/BHoM/documentation/wiki/Adapter-Actions)_

▶️ Next read: _[The CRUD methods](https://github.com/BHoM/documentation/wiki/The-CRUD-methods)_

___________________________________________________________________

<br/>

> ## :warning: Note :warning:
> Before reading this page, please check out:
> - [Getting started for developers](https://github.com/BHoM/documentation/wiki/Getting-started-for-developers)
> - [Introduction to BHoM_Adapter](https://github.com/BHoM/documentation/wiki/Introduction-to-the-BHoM_Adapter)
> - [Adapter Actions](https://github.com/BHoM/documentation/wiki/Adapter-Actions)


<br/>

This page explains how to develop what we call a **Toolkit**.

<br/>

___________________________________________________________________

<br/>


## Contents

<!-- Start Document Outline -->

* [What is a Toolkit?](#what-is-a-toolkit)
* [Create a new software Toolkit using the BHoM Toolkit Template](#create-a-new-software-toolkit-using-the-bhom-toolkit-template)
	* [Installing the BHoM Toolkit Template](#installing-the-bhom-toolkit-template)
	* [Create the Toolkit using the Template](#create-the-toolkit-using-the-template)
* [Implement the Adapter](#implement-the-adapter)
	* [Main Adapter file and constructor](#main-adapter-file-and-constructor)
     * [The Adapter Settings](#the-adapter-settings)
	* [Implement the CRUD methods](#implement-the-crud-methods)
	* [Additional methods and properties](#additional-methods-and-properties)
	* [Dependency types](#dependency-types)
	* [Comparers](#comparers)
     * [Overriding the Adapter Actions](#overriding-the-adapter-actions)


* [Set up a repo without using the template (not recommended)](#additional-note-set-up-a-repo-without-using-the-template-not-recommended)


<!-- End Document Outline -->

<br/>

___________________________________________________________________

<br/>

## What is a Toolkit?

A Toolkit is a Visual Studio solution that can contain one or more of the following:
- A [BHoM_Adapter](https://github.com/BHoM/documentation/wiki/Introduction-to-the-BHoM_Adapter) project, that allows to implement the connection with an external software.
- A [BHoM_Engine](https://github.com/BHoM/documentation/wiki/BH.Engine-%E2%80%90-Create-New-Algorithms) project, that should contain the Engine methods specific to your Toolkit.
- A [BHoM_oM](https://github.com/BHoM/documentation/wiki/BH.oM-%E2%80%90-Define-New-Objects) project, that should contain any oM class (types) specific to your Toolkit.

In order to implement a new Toolkit, we prepared a Toolkit Template that does all the scaffolding for you: [create an new Toolkit using the BHoM Toolkit Template](https://github.com/BHoM/documentation/wiki/BH.Adapter-%E2%80%90-Linking-to-Commercial-Software/_edit#create-a-new-software-toolkit-using-the-bhom-toolkit-template).

Once you have created the Visual Studio solution using the template, you only need to [implement the Adapter](https://github.com/BHoM/documentation/wiki/BH.Adapter-%E2%80%90-Linking-to-Commercial-Software/_edit#implement-the-adapter), and any Engine method and/or oM class that the Adapter should be using.

Let's get started!

## Create a new software Toolkit using the BHoM Toolkit Template

### Installing the BHoM Toolkit Template
This will install the Template in the system and it is required only once per machine.

Take SoftwareName_Toolkit.zip from the [documentation repo](https://github.com/BHoM/documentation/tree/master/templates) and copy it over to your Visual Studio `ProjectTemplates` folder, generally in: `C:\userName\Documents\Visual Studio 20xx\Templates\ProjectTemplates`

Reboot Visual Studio. 

### Create the Toolkit using the Template

0. Open Visual Studio. Do File --> New Project and search for "BHoM". Select the template "BHoM Toolkit Template".

1. If Visual Studio displays the checkbox "_Place solution and project in the same directory_" (VS version 2019 onwards), select it:

   ![image](https://user-images.githubusercontent.com/6352844/66499525-e7c6f000-eab7-11e9-98da-bd5b82c0b2c4.png)

   
   (For all other VS versions, just make sure that the checkbox ["Create directory for solution" is ticked](https://user-images.githubusercontent.com/6352844/66499935-a256f280-eab8-11e9-8378-4fae4acf6793.png)))

2. Specify your "SoftwareName" as the name of the solution. [PascalCase](https://en.wiktionary.org/wiki/Pascal_case), no spaces.

3. As parent root folder, specify the folder where you keep all other BHoM repos (generally, your GitHub folder `C:\Users\userName\GitHub\`). 

4. Confirm to create the new Toolkit solution.

This will result in a folder under your GitHub folder, such as `...\GitHub\SoftwareName`, with the template code inside, and the solution will open in Visual Studio.

Once the solution is created:

5. Close Visual Studio.

6. (Applies only if you couldn't do step 1. "_Place solution and project in the same directory_")

   Go in the repo folder, which will be called "SoftwareName". It will contain only the solution file "SoftwareName.sln" and another folder "SoftwareName".
   
   Enter in this "SoftwareName" folder, take all the folders and files and move them one folder up, so they sit together with the .sln file. 
   
   Delete the resulting empty folder "SoftwareName".

7. Rename the solution name and the folder name: 
   
   7.1. Add "_Toolkit" to the solution name
   
   7.2. Add "_Toolkit" to the toolkit containing folder name.

8. Open the solution again.

   If you could do step 1. "_Place solution and project in the same directory_", everything will be working and you are good to go.

   Otherwise, if you couldn't do step 1, you will get "Project loading errors" due to the folder renaming of step 7. To correct:
   
     In Solution Explorer, right click each project and do "Remove".
     Then right-click on the Solution name and do "Add Existing Project". 
     Browse and select the `SoftwareName_Adapter`, `SoftwareName_Engine` and `SoftwareName_oM` projects in their new location.

## Implement the Adapter

The template creates the correct file names, class names and namespaces to be used for you. 

### Main Adapter file and constructor
The main Adapter file sits in the root of the Adapter project and must have a name in the format `SoftwareNameAdapter.cs`.

The content of this file should be limited to the following items:
- The constructor of the Adapter. You should always have only one constructor for your Adapter.   
You may add input parameters to the constructor: these will appear in any UI when an user tries to create it.  
The constructor should define some or all of the Adapter properties:
   - the Adapter Settings;
   - the Adapter Dependency Types;
   - the Adapter Comparers;
   - the AdapterIdName;
   - any other protected/private property as needed.
- A few protected/private fields (methods or variables) that you might need share between all the Adapter files (given that the Adapter is a `partial` class, so you may share variables across different files). Please limit this to the essential.

### The Adapter Settings
The Adapter Settings are global `static` settings valid for all instances of your Toolkit Adapter.

It means that these settings are independent of what Action your Toolkit is doing (unlike the [ActionConfig](https://github.com/BHoM/documentation/wiki/Adapter-Actions---advanced-parameters#actionconfig)).

The base BHoM_Adapter code gives you extensive explanation in the comments about them. 

We will encounter a few of them in more detail in other sections of the wiki.

### Implement the CRUD methods

The CRUD folder should contain all the needed CRUD methods. 

You can see the [CRUD methods implementation details in their dedicated page](https://github.com/BHoM/documentation/wiki/The-CRUD-methods).

Here we will cover a convention that we use in the code organisation: the CRUD "interface methods".

In the template, you can see how for all CRUD method there is an interface method called `ICreate`, `IRead`, etc.

These interface methods are the ones called by the adapter. You can then create as many CRUD methods as you want, even one per each object type that you need to create. The interface method is the one that will be called as appropriate by the Adapter Actions. From there, you can dispatch to the other CRUD methods **of the same type** that you might have created.

For example, [in GSA_Toolkit you can find something similar to this](https://github.com/BHoM/GSA_Toolkit/blob/c5bcd1af40a51a9e1e850202523e5f00621edd1b/GSA_Adapter/CRUD/Create.cs#L42-L61):
```cs
        protected override bool ICreate<T>(IEnumerable<T> objects, ActionConfig actionConfig = null)
        {
           return CreateObject((obj as dynamic));
        }
```

The the statement `CreateObject((obj as dynamic))` does what is called **dynamic dispatching**. It calls automatically other Create methods (called `CreateObject` - all [overloading](https://www.geeksforgeeks.org/c-sharp-method-overloading/) each other) that take different object types as input.



### Additional methods and properties
The mapping from the Adapter Actions to the CRUD methods does need some help from the developer of the Toolkit. 

This is generally done through additional methods and properties that need to be implemented or populated by the developer.

* Pushing of dependant objects
* Merging objects deemed to be the same
* Merging incoming objects with objects already existing in the model
* Applying an software specific 'id' to the objects being pushed


### Dependency types

This is an important concept:

> **BHoM does not define a relationship chain between most Object Types.**

This is because our Object Model aims to be as abstract and context-free as possible, so it can be applied to all possible cases.

If we were to define a relationship between all types, things would be more complicated than they already are. A typical scenario is the following.
Some FE analysis software define Loads (e.g. weight) as independent properties, that can be Created first and then applied to some objects (for example, to a beam).
Others require you to first define the object owning the Load (e.g. a beam), and then define the Load to be applied to it (the weight).

We can't have a generalised relationship between the beams and the loads, because not all external software packages agree on that. We should pick one. So instead, we pick none.

> #### Note: optional feature
> You can also avoid creating a relationship chain at all - if you are fine with exporting a flat collection of objects.   You can activate/deactivate this Adapter feature by configure the Setting: `m_AdapterSettings.HandleDependencies` to true or false. If you enable this, you must implement `DependencyTypes` as explained below.


#### Dependency types in practice
We solve this situation by defining the `DependencyTypes` property:
```cs
Dictionary<Type, List<Type>> DependencyTypes { get; }
```
This is a property of the single Adapter – that is, it can be different for different software connections.

The Toolkit developer should populate this accordingly to the inter-relationships that the BHoMObject hold in the perspective of the external software.

The Dictionary key is the Type for which you want to define the Dependencies; the value is a List of Types that are the dependencies.

An example [from GSA_Toolkit](https://github.com/BHoM/GSA_Toolkit/blob/c5bcd1af40a51a9e1e850202523e5f00621edd1b/GSA_Adapter/GSAAdapter.cs#L59-L68):
```cs
DependencyTypes = new Dictionary<Type, List<Type>>
{
    {typeof(BH.oM.Structure.Loads.Load<Node>), new List<Type> { typeof(Node) } },
    ...
}
```


### Comparers
The comparison between objects is needed in many scenarios, most notably [in the Push, when you need to tell an old object from a new one](https://github.com/BHoM/documentation/wiki/Adapter-Actions#push).

In the same way that the BHoM Object model cannot define all possible relationships between the object types, it is also not possible to collect all possible ways of comparing the object with each other. Some software might want to compare two objects in a way, some in another.

> #### Note: optional feature
> You can also avoid creating a default comparers - if you are fine for the BHoM to use the default C# [IEqualityComparer](https://msdn.microsoft.com/en-us/library/ms132151(v=vs.110).aspx).  

#### Adapter Comparers in practice

By default, if no specific Comparer is defined in the Toolkit, the Adapter uses the [IEqualityComparers](https://msdn.microsoft.com/en-us/library/ms132151(v=vs.110).aspx) to compare the objects. 

There are also some specific comparers for a few object types, most notably:
* [Node comparer - by proximity](https://github.com/BHoM/BHoM_Engine/blob/master/Structure_Engine/Objects/EqualityComparers/NodeDistanceComparer.cs)
* [BHoMObject name comparer](https://github.com/BHoM/BHoM_Engine/blob/master/BHoM_Engine/Objects/EqualityComparers/BHoMObjectNameComparer.cs)

However you may choose to specify different comparers for your Toolkit. You must specify them in the Adapter Constructor.

An example [from GSA_Toolkit](https://github.com/BHoM/GSA_Toolkit/blob/c5bcd1af40a51a9e1e850202523e5f00621edd1b/GSA_Adapter/GSAAdapter.cs#L50-L57):
```cs
            AdapterComparers = new Dictionary<Type, object>
            {
                {typeof(Bar), new BH.Engine.Structure.BarEndNodesDistanceComparer(3) },
                ...
            };
```

### Overriding the Adapter Actions

> **This should be seen as a last resort if the previous logic doesn't do the job for you!**

If you *need to* re-implement one or more of the Adapter Actions for some specific reason, you are always able to do so. 
 
That is because all Action methods are [defined as `virtual`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual), so [you can `override` them](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override).  

This might be needed only in very particular cases. For example, your target software or platform allows only _extremely simple interaction_ (for example, its API is very limited). 

Please make the effort to adhere to the framework we have put in place. It pays off! Reach us out for questions!

<br/><br/>

-----------------------------------------------------------------------------------------------------------
<br/>

> ## Additional note: set up a repo without using the template (not recommended)
>
> ### Set up a new visual studio solution
> * The name of the visual studio **solution** and also the repository should be 'SoftwareName'_Toolkit. 
> * For the general case this solution will contain one or two **projects**:
> * 'SoftwareName'_Adapter - Main project that will contain all methods for communication with the software.
> * 'SoftwareName'_Engine - Optional project to host helper methods not requiring any connection with the application. 
> Could be thing as converters and queries to get out specific information required for the software.
> 
> ### Content of the projects
>
> #### Adapter project
> The _Adapter project should have the following folder and file structure (Example from the GSA_Adapter):
> <img src="https://user-images.githubusercontent.com/6352844/66329918-4741c600-e927-11e9-9d30-a5f828669c4c.png" width=200>
> 
> All files in this project should be part of a partial class called 'SoftwareName'Adapter. The main file .cs in the project called the same thing should be inheriting from the `BHoMAdapter`. The namespace used should be `BH.Adapter.'SoftwareName'` (Example from gsa adapter):
>
> ```cs
> namespace BH.Adapter.GSA
> {
>     public partial class GSAAdapter : BHoMAdapter
>     {
>         //Basic code for the adapter constructor, local fields and properties in this file
>     }
> }
> 
> ```
> #### Engine project
> 
> The engine project should follow the guidlines outlined here: [the Engine](BH.Engine-%E2%80%90-Create-New-Algorithms)
> 
> Namespace for this repo should be `BH.Engine.'SoftwareName'`