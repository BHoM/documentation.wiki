Below you will find the theory about the **BHoM Adapter**.

To attach a new software to the BHoM framework, you can have a look at our [guide to build a **BHoM Toolkit**](The-BHoM-Toolkit).

<!-- Start Document Outline -->

* [Main Concepts](#main-concepts)
	* [What is an adapter?](#what-is-an-adapter)
	* [The Adapter Interface](#the-adapter-interface)
	* [Your Toolkits' Adapter extends the base BHoM_Adapter](#your-toolkits-adapter-extends-the-base-bhom_adapter)
	* [Adapter actions (Public Adapter methods)](#adapter-actions-public-adapter-methods)
	* [Adapter actions simple description](#adapter-actions-simple-description)
	* [The Core Adapter Methods](#the-core-adapter-methods)
* [Advanced BHoM_Adapter topics](#advanced-bhom_adapter-topics)
	* [Public Adapter Methods - advanced parameters](#public-adapter-methods---advanced-parameters)
		* [Requests](#requests)
		* [Config](#config)
		* [Data Tags](#data-tags)
	* [How the Public Adapter Methods work](#how-the-public-adapter-methods-work)
		* [Execute](#execute)
		* [Delete](#delete)
		* [UpdateProperty](#updateproperty)
		* [Pull](#pull)
		* [Push](#push)
	* [The CRUD paradigm](#the-crud-paradigm)
	* [Adapter actions: description in terms of CRUD](#adapter-actions-description-in-terms-of-crud)
* [How to Create Your Own Adapter?](#how-to-create-your-own-adapter)
* [Notes](#notes)

<!-- End Document Outline -->

# Main Concepts

## What is an adapter?
As shown in the [Structure of the BHoM framework](https://github.com/BHoM/documentation/wiki/Structure-of-the-BHoM), an adapter is the piece of code responsible to actuate the connection (import/export) between different software packages.

More exactly, the Adapter takes care of the translation between a specific software proprietary representation of an object, transforming it in our BHoM representation.



## The Adapter Interface

The [BHoM_Adapter](https://github.com/BHoM/BHoM_Adapter) is yet another repository containing a Visual Studio solution, with one main Project called `BHoM_Adapter`.

![image](https://user-images.githubusercontent.com/6352844/66472698-b6353100-ea85-11e9-8f4a-bbc9cc7abea3.png)

This project takes care of the **backing actions** needed to link a software to another software. It's the core communication interface that the BHoM exposes to allow for information interchange between different software packages.

It's important to keep in mind that the **BHoM_Adapter should be seen as the *background helper* to connect between different software**. 

This is because when you actually want to implement a new software connection, or work on an existing one, you will have to create and work not on the BHoM_Adapter, but on a specific **Toolkit**.


## Your Toolkits' Adapter extends the base BHoM_Adapter
This important aspect needs to be understood here:

> when you want to create the connection between the BHoM and another software, you will have to create what is called a **Toolkit**. A **Toolkit** is yet another repository that contains a Visual Studio solution. **A Toolkit is backed by (meaning that it contains, or better, *extends*) the BHoM_Adapter**. 

A Toolkit can be seen as the *a concrete implementation of the BHoM_Adapter*, meaning that it's the piece of code that actually implements the connection between different software.

You can read more on the Toolkit [here](The-BHoM-Toolkit).


## Adapter actions (Public Adapter methods)
 
First and foremost feature of the BHoM_Adapter are the its **Adapter Actions**, or *Public Adapter methods*. Those methods are first defined in the `BHoMAdapter.cs` file.

The Actions correspond to the front-end methods available to the end-user to connect BHoM with any external software. 

For example, in Grasshopper, there will be a component representing each action, so as in Dynamo; in the same way, in Excel you will find formulas corresponding to these methods. To see them in their UI context, taking the example of Grasshopper, you can find these methods in the *Adapter* subcategory:

![image](https://user-images.githubusercontent.com/6352844/66472723-c4834d00-ea85-11e9-898c-a2345a2c09bf.png)

So what are the Adapter actions?

## Adapter actions simple description

They are actually an advanced concept, of which for now you just need to know the existence and some general things. Let's have a first overview of them all:

* **Push**: if objects don't exist yet, they are created, if they do, they will be replaced. It will also handle the case where the number of objects changes between pushes.
* **Pull**: This simply grabs all the objects that satisfy a certain *query*. If no query is specified, all the objects of the connected model will be taken. You can read more about the *queries* in a later paragraph.
* **UpdateProperty**: Instead of replacing/modifying entire objects, this will update one of their property with a new value.
* **Delete**: This will delete all the objects that match a specific filter.
* **Execute**: This is used to ask the external software to execute a specific command such as _Run analysis_, for example.

An important thing to notice and understand – as you might have guessed from their description – is that **these methods take care of basic, fundamental things, like ID assignment, avoiding object duplication, distinguishing which object needs updating versus replacing, etc.** 







The following is an excerpt of the `BHoMAdapter.cs` file contained in the "BHoM_Adapter" project.


The Public Adapter Methods have been designed to be as useful and flexible as they can possibly be. Their definition has been *abstracted* as much as possible, so *they can be validly applied across any kind of implementation*, with a minimum required effort. If you need to, you can also *override* them.

This means that when you want to contribute to the BHoM and create a new software connection, **you will not need to implement the Public Adapter Methods**, at least in most of the cases.

So what is it that you need to implement? 

The answer is: the so called ***Core** Adapter Methods*.

> **Additional note: overriding the Public Adapter Methods**
>
> If you *need to* re-implement one or more of the adapter methods for some specific reason, you are always able to do so.  
That is because all those methods are [defined as `virtual`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual), so [you can `override` them](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override).  
> 
> This might be required only in very particular cases.

> **Additional note: why have we chosen the "Adapter Actions" strategy? Why using 5 different methods, and not something simpler, like "Export" and "Import"?**
>
> We have tailored the Public Adapter Methods to balance two competing aspects:
> 1) Maximise code scalability[^1];
> 2) Maximise ease of use.
> 
> You will find more information in the advanced parts of the wiki below.


## The *Core Adapter Methods*

Again, remember that the Adapter Actions introduced above (i.e. the `Push`, `Pull`, etc.) are ready to be used for any new software connection you might want to implement. 

> *(The only exception is the `Execute` method, which in general is too software-specific and needs a ad-hoc implementation, but in most cases it might just not be needed. That's not important here. Further explanation can be found in a later section.)* 

This means that **the ID assignment, duplication checking, replacing/updating, etc. will be done for you** when using the Adapter Actions. You can focus on the part related to the specific software you want to connect - basically, you don't need to now much more than that specific software's API.

*You can focus on what makes your implementation of the BHoM_Adapter unique instead of worrying about all the background operations*.

Introducing the **<u>Core</u> Adapter Methods**. These methods are what make *your implementation of the BHoM_Adapter* unique. For example, any COM call (calls to the Software API) go in those methods. When you develop or newly implement a software connection, you will mostly write your code in the Core Adapter methods.

So where are those Core Adapter methods? Where do you write your code?

As you will recall from what we said at the start, an *implementation of the BHoM_Adapter* is also called **Tookit**. The Toolkit is yet another solution contained in another repository; it's where you define your Core Adapter methods, among other things. It's the main repository that you will have to work with, and the only one in most of the cases! 

This is why you should now head to the Wiki page dedicated to the Toolkits. You can come back here to deepen your understanding of the BHoM_Adapter later on, in case you need to work on it for some specific need.


> **Important note: <u>read the Toolkit wiki</u>!**
> 
> The rest of the topics on this page can be considered advanced, and skipped by people who wish to quickly get their hands on the BHoM and start contributing. You can always read on later when you have doubts.  
> 
> You can safely go to <u>[the **Toolkit** wiki page](https://github.com/BHoM/documentation/wiki/The-BHoM-Toolkit)</u>.


# Advanced BHoM_Adapter topics

> **Advanced topics**  
> The following part takes for granted that you have an understanding of what a **Toolkit** is.
>
> Before proceeding, have a look at <u>[the **Toolkit** wiki page](https://github.com/BHoM/documentation/wiki/The-BHoM-Toolkit)</u>.


## Public Adapter Methods - advanced parameters

As we said, to each Adapter Action corresponds a *Public Adapter Method*. Let's have a look at them in their context.

 ```c#
namespace BH.Adapter
{
    public abstract partial class BHoMAdapter 
    {
        ...

        /***************************************************/
        /**** Public Adapter Methods                    ****/
        /***************************************************/

        public virtual List<IObject> Push(IEnumerable<IObject> objects, string tag = "", Dictionary<string, object> config = null) {...}

        public virtual IEnumerable<object> Pull(IRequest request, Dictionary<string, object> config = null) {...}

        public virtual int UpdateProperty(FilterRequest filter, string property, object newValue, Dictionary<string, object> config = null) {...}

        public virtual int Delete(FilterRequest filter, Dictionary<string, object> config = null) {...}

        public virtual bool Execute(string command, Dictionary<string, object> parameters = null, Dictionary<string, object> config = null) {...}

        /***************************************************/

        ....
    }
}
```  

As it can be noted, all Public Adapter Method take some kind of input parameter.

Some of those parameters are quite self-explanatory. For example, the `Push` method takes a `IEnumerable<IObject> objects`, representing the object you want to push. The `Execute` method takes a `string` called `command` representing the command to be executed.

That leaves us with some other parameters that need an explanation: the **Requests** (`IRequest` and `FilterRequest`), the **Config** (`Dictionary<string, object> config`) and the **Data Tags** (`string tag`). We will now go through them.

### Requests

Requests (formerly called Queries) are used to define the results you want to receive from the external software. 

The Request will most commonly be a simple filtering request, that basically filters out by object type. An example of this is the [`FilterRequest`](https://github.com/BHoM/BHoM/blob/51113dbafd41c1afa11916ce98348641bae884ab/Data_oM/Requests/FilterRequest.cs#L28-L41).

This kind of Request contains a Tag field and a Type field. It means that if any match is found between objects that have the same Tag or Type specified in the Request, the Pull will return those objects.

In general, however, Requests can range from simple filters to define the object you want to be sent, to elaborated ones where you are asking the external tool to run a series of complex data manipulation and calculation before sending you the result. 

> **Additional note: batch requests**
>
> For the case of complex queries that need to be executed batched together without returning intermediate results, you can use a `BatchRequest`. 

> **Additional note: Mongo requests**
> 
> For those that use Mongo already, you might have noticed how much faster and convenient it is to let the database do the work for you instead doing that in Grasshopper. It also speeds up the data transfer in cases where the result is small in bytes but involves a lot of data to be calculated.

### Config

The config parameters are there in case your adapter provides extra options to the user. Most of the adapters will probably not need this so this is an optional parameter by default.

### Data Tags

When objects are pushed, it is important to have a way to know which objects they are replacing (if any). If the number of objects changes between pushes, you cannot rely on unique identifiers or other solutions that match the objects one-to-one. The problem is especially clear when you are pushing less objects than the last push. Attaching a unique tag to all the objects being pushed as a group is a lightweight and flexible way to find those objects later. For those using D3.js, it is equivalent to attaching a class to html elements. For those using Mongo or Flux, this is similar to the concept of key. 

Keep in mind that some objects might end up with multiple tags. For example, if I push a set of bars to a structural analysis software with the tag "bars1", everything that those bars need to be fully defined will be pushed as well (i.e. the nodes, section properties, materials,...). Let's say I now push another set of bars corresponding to an adjacent part of the building with the tag "bars2", it might be that some of the nodes, section properties and materials will be common between those two groups. The common elements will therefore end up with two tags on them. If I then delete the elements with the tag "bars1", only the tag "bars2" will remain".  

At the moment, each external software will likely require a different solution to attach those tags to the objects. If the software doesn't provide any solution to group objects or tag them, most of them provide a _Name_ that can be used to save both the BHoM name of the object followed by the tags. The convention we are using for that is "Name __Tags__:tag1_/_tag2_/_tag3" for an object that has 3 tags attached to it. This is obviously a bit of a hack and will be replaced by a more permanent solution when databases (i.e. Mongo) become more mainstream as a workflow. Tags will then be stored on a database along with other relevant information such as object's history every time an object is being pushed to any adapter.  



## How the Public Adapter Methods work

Now that we have covered all the basics, we can go in more detail for all of the adapter methods.

### Execute

The Execute action is the simplest to explain. It is defined as follows:

```c#
bool Execute(string command, Dictionary<string, object> parameters = null, Dictionary<string, string> config = null);
```

The _Execute_ method provides a way to ask your software to do things that are not covered by the other methods. A few possible cases are asking the tool to run some calculations, print a report, save,... A dictionary of parameters is also provided if needed. In the case of print for example, it might be the folder where the file needs to be saved and the name given to the file. 

The method returns _true_ if the command was executed successfully.


### Delete

The Delete action is defined as follows:
```c#
int Delete(FilterRequest filter, Dictionary<string, string> config = null);
```

This method deletes every object that matches the filter. As discuss earlier, a frequent filter will be the type of object (i.e. BHoM object class) and the tag used to push it. Keep in mind that an object with multiple tags on it will only see that tag removed from it but will not be deleted until the tag provided by the filter is the only one on the object. This guaranties that elements created by other people/teams will not be damaged by your delete.

The method return the number of elements that have been deleted.


### UpdateProperty

The UpdateProperty action is defined as follows:
```c#
int UpdateProperty(FilterRequest filter, string property, object newValue, Dictionary<string, string> config = null);
```

This method allows to modify existing objects by changing one of their property. The filter is used to define the objects that will be updated similarly to the filter used in _Delete_. The _property_ parameter corresponds to the name of the property the user wants to modify on all the objects matching the filter. Finally, the _newValue_ parameter is defining the new value that needs to be assigned to the corresponding property on all those objects.

For example, to change the section property of all the bars with the tag "bars1", we would call
```c#
SectionProperty newSectionProperty = ...;
int nb = UpdateProperty(new BaseFilter {Type: typeof(Bar), Tag: "bars1"}, "SectionProperty", newSectionProperty);
```

Notice that the object newValue could be a list as long as the size of the list corresponding to the number of objects matched by the filter. In that case, each object will have its property modified with the value found in the corresponding index in _newValue_. This is the same behaviour as provided by Grasshopper.

For example, to change the location of all the nodes with the tag "nodes1", we would call
```c#
List<Point> newPositions = ...
int nb = UpdateProperty(new BaseFilter {Type: typeof(Node), Tag: "nodes1"}, "Point", newPositions);
```

If the number of new values doesn't match the number of filtered objects (or isn't a single item), the update will fail.

The UpdateProperty method returns the number of objects that have been updated successfully.


### Pull

The Pull action is defined as follows:
```c#
IEnumerable<object> Pull(IRequest request, Dictionary<string, string> config = null);
```

This method essentially provides a way to get objects from the external software based on a specific Request (which is essentially a query), as discussed in [its related section](#requests).

Note that the method returns a list of `object`, because the pulled objects are not necessarily BHoM objects (such as strings, numbers, but also any other type, really).

#### Object casting for pulled objects

The Pull method returns a list of objects because you can potentially pull any kind of data from your adapter. 

Even if you have pushed `IBHoMObjects` to, say, a .json file using the FileAdapter, and you now want to pull those BHoMObjects back, you will have to keep in mind that some sub-properties of those BHoMObjects could be non-BHoMObjects (e.g. you could have stored anything in their `CustomData` property).

So how should you deal with object pulled out of an adapter? Let's make an example.

Say you have pulled a list of objects and you have stored them in a `List<object> resultList`.

If you are confident about the type of object you are pulling, e.g. you know you will pull only BHoMObjects, you can use `resultList.Cast<BHoMObject>()`. 

Otherwise, you can use `resultList.OfType<BHoMObject>()`. 

The first option is faster, the second is safer. 



### Push

The Push action is defined as follows:
```c#
List<IObject> Push(IEnumerable<IObject> objects, string tag = "", Dictionary<string, string> config = null);
```

This method pushes the list of objects provided by the first parameter and attaches a tag to them. As discussed above, the Push will actually either create, replace, update or even delete some objects based on the category they fall in.

Let's look at the Venn diagram between the new objects being pushed and the objects with that tag already existing in the external software. 

[[/images/VennDiagram.png]]

The new objects that are not found in the software will simply be created. The objects that are both found in the new and the existing set will be replaced. Finally, the objects that are not found in the new set are simply deleted. Obviously, all objects without the matching tag will simply be ignored.

In practice, things are a bit more complicated since we also need to take care of merging objects that are the same even if they don't share a tag. This is why we provide a series of helper functions for the push so those implementing a new adapter don't have to solve this problem again. We will discuss this in details in the next section. The section after that will focus on what you need to do if you want to create your own adapter.

> **Side note: code restructuring**
> 
> `tl;dr` The code of the Adapter is currently being reviewed/changed and in the future you might have to apply some minor changes to your code in order to make it work again.  
> 
> *The following explanation is very niche and can be safely skipped.* 
> 
> The key difference from what is presented here is the replacement of the Dictionaries for config (all methods) and parameters (for Execute method) with type strong representations. This will allow for a more explicit user interface instead of leaving the user guessing what the config/parameters dictionary keys could be. 
>
> The ErrorLog property will also be removed in favour of the more general error logging system provided by the reflection engine. 
>
> Finally, we are also looking into using a _type strong_ solution for storing the data related to external software (e.g. IDs assigned to the objects by Revit) instead of the current use of the `CustomData` property of the BHoM object.
>
> Again, these things will affect only very specialised applications and should only require very little change in your Toolkits once they go live.



## The CRUD paradigm

There is a whole series of issues that the BHoM takes care of behind the curtains. For example, the BHoM checks for whether an object has been created already in the connected software, for ID duplication, if a certain action is allowed, etc.

A very common **paradigm** that describes **all the possible action types** is [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete). This paradigm says that, regardless of the connection being made, the connection actions can be always categorized as:
* **C**reate
* **R**ead
* **U**pdate
* **D**elete

Let's do some first considerations on those actions:

- Read and Delete are quite self-explanatory; in addition, regardless of the context, they are usually quite straightforward to implement.  

- Create and Update, on the other hand, can sometimes overlap.

Let's consider for example the case where we are _pushing_ BHoM objects from Grasshopper to an external software. The first time those objects are pushed, we expect them to be *created* in the external software. The following times we expect the existing objects to be *updated* (or *replaced*) by the new ones. 

If we kept the "update" behaviour completely separate from the "create" one, the end user would have to manually do quite a lot of work between different exports. For example, after a first *push* done in Grasshopper, the end user would be required to re-wire everything into an "update" component - since a first export was already done.

This is why we settled for the current intermediate solution, which we will further explain below.

> **Another possible paradigm**
>
> If we put _Delete_ aside for a moment, an alternative paradigm to consider would be **I/O**. This is nothing more than a simple interface of type Push vs Pull, Write vs Read, To vs From, however you want to call it.
This is what we used in an earlier version of the BHoM, the 1.0.  
While this might be sufficient in a lot of cases, and might simplify the overall code structure quite a lot, it doesn't always leave the user with enough control on what is going on, so we opted for the current solution.

## Adapter actions: description in terms of CRUD

 * **Push**: this covers both Create and Replace. If objects don't exist yet, they are created, if they do, they are being replaced. It will also handle the case where the number of objects changes between pushes. This is by far the most complicated operation so it will be presented in more details later.
 
* **Pull**: This is essentially a simple call to _Read_ and that grab all the objects corresponding to a query (`IRequest`). There is some additional logic related to technicalities, for instance how we deal with different IRequests and different object types (IBHoMObject vs IObjects vs IResults, etc).

* **Move**: Move performs a Pull and then a Push. It's greatly helpful in converting a model from a software to another without having to load all the data in the UI (i.e., doing separately a Pull and then a Push), which would prove too computationally heavy for larger models.

* **UpdateProperty**: Instead of replacing/modifying entire objects, this will update one of their property with a new value. This is not much used, but it can be useful to override only the minimum required amount of information from the objects.


* **Delete**: This will delete all the objects that match a specific filter. It is essentially a call to Delete.
* **Execute**: This is used to ask the external software to execute a specific command such as _Run_.



# How to Create Your Own Adapter?

In order to simplify the task of creating a new adapter we provide a template that you can use to give you a solid starting point. You can find more information on our [guide to build a **BHoM Toolkit**](The-BHoM-Toolkit).

# Notes

[^1]: Quoting [this very well written article about Scalability](https://blog.sarasarya.com/what-the-hell-is-scalable-code-anyway-f6626ad78227), we can say that Code scalability means "that if a new requirements come to you, in how much of a change, you can adapt to that requirement. The lesser the lines required, the more scalable the code is". 