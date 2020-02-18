Below you will find the theory about the **BHoM Adapter**.

To attach a new software to the BHoM framework, you can have a look at our [guide to build a **BHoM Toolkit**](The-BHoM-Toolkit).

<!-- Start Document Outline -->

* [Main Concepts](#main-concepts)
	* [What is an adapter?](#what-is-an-adapter)
	* [The Adapter Interface](#the-adapter-interface)
	* [Your Toolkits' Adapter extends the base BHoM_Adapter](#your-toolkits-adapter-extends-the-base-bhom_adapter)
	* [Adapter actions](#adapter-actions)
	* [Adapter actions simple description](#adapter-actions-simple-description)
	* [The Core Adapter Methods](#the-core-adapter-methods)
* [Advanced BHoM_Adapter topics](#advanced-bhom_adapter-topics)
	* [Public Adapter Methods - advanced parameters](#public-adapter-methods---advanced-parameters)
		* [Requests](#requests)
		* [ActionConfig](#actionconfig)
		* [Data Tags](#data-tags)
* [How the Adapter Actions work](#how-the-adapter-actions-work)
	* [The CRUD paradigm](#the-crud-paradigm)
	* [CRUD methods description](#crud-methods-description)
		* [Create](#create)
		* [Read](#read)
		* [Update](#update)
		* [Delete](#delete)
			* [Note: Deletion of objects with tag](#note-deletion-of-objects-with-tag)
	* [Adapter actions: description in terms of CRUD](#adapter-actions-description-in-terms-of-crud)
		* [Push](#push)
		* [Pull](#pull)
		* [Move](#move)
		* [Remove](#remove)
		* [Execute](#execute)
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


## Adapter actions 
 
First and foremost feature of the BHoM_Adapter are the its **Adapter Actions**.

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

As you will recall from what we said at the start, an *implementation of the BHoM_Adapter* is always contained in a **Tookit**. 

The Toolkit is a solution contained in another repository; it's where you define your Core Adapter methods, among other things. It's the main repository that you will have to work with, and the only one in most of the cases! 

If you are unfamiliar with Toolkits, you should now head to the [Wiki page dedicated to the Toolkits](the **Toolkit** wiki page](https://github.com/BHoM/documentation/wiki/The-BHoM-Toolkit)). It's also usually enough to get you started.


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

As it can be noted, some Adapter Actions take particular input parameters that need to be explained: 

- the **Requests**, 
- the **ActionConfig**,
- the **Data Tags**.

### Requests

Requests are an input to the Pull adapter Action. 

They were formerly called Queries and are exactly that: Queries. You can specify a Request to do a variety of things that always involve Pulling data in from an external application or platform. For example:
- you can Request the results of an FE analysis from a connected FEM software,
- specify a GetRequest when using the HTTP_Toolkit to download some data from an online RESTFul Endpoint
- query a connected Database, for example when using Mongo_Toolkit.

Requests can be defined in Toolkits to be working specifically with it.

You can find some requests that are compatible with all Toolkits in the base BHoM object model.
An example of those is the FilterRequest.

The FilterRequest is a common type of request that basically requests objects by some specified type. See [`FilterRequest`](https://github.com/BHoM/BHoM/blob/51113dbafd41c1afa11916ce98348641bae884ab/Data_oM/Requests/FilterRequest.cs#L28-L41).

In general, however, Requests can range from simple filters to define the object you want to be sent, to elaborated ones where you are asking the external tool to run a series of complex data manipulation and calculation before sending you the result. 

> **Additional note: batch requests**
>
> For the case of complex queries that need to be executed batched together without returning intermediate results, you can use a `BatchRequest`. 

> **Additional note: Mongo requests**
> 
> For those that use Mongo already, you might have noticed how much faster and convenient it is to let the database do the work for you instead doing that in Grasshopper. It also speeds up the data transfer in cases where the result is small in bytes but involves a lot of data to be calculated.

### ActionConfig

The  ActionConfig is an object type used to specify any kind of Configuration that might be used by the Adapter Methods. 

The base ActionConfig provides some configurations that are available to all Toolkits (you can find more info about those in the code itself).

You can inherit from the base ActionConfig to specify your own in your Toolkit. For example, if you are in the SpeckleToolkit, you will be able to find:
- SpecklePushConfig: inherits from ActionConfig
- SpecklePullConfig: inherits from ActionConfig

this allows some data to be specified when Pushing/Pulling. 

ActionConfig is an input to _all Adapter methods_, so you can reference configurations in any method you might want to override.

### Data Tags

When objects are pushed, it is important to have a way to know which objects they are replacing (if any). If the number of objects changes between pushes, you cannot rely on unique identifiers or other solutions that match the objects one-to-one. The problem is especially clear when you are pushing less objects than the last push. Attaching a unique tag to all the objects being pushed as a group is a lightweight and flexible way to find those objects later. For those using D3.js, it is equivalent to attaching a class to html elements. For those using Mongo or Flux, this is similar to the concept of key. 

Keep in mind that some objects might end up with multiple tags. For example, if I push a set of bars to a structural analysis software with the tag "bars1", everything that those bars need to be fully defined will be pushed as well (i.e. the nodes, section properties, materials,...). Let's say I now push another set of bars corresponding to an adjacent part of the building with the tag "bars2", it might be that some of the nodes, section properties and materials will be common between those two groups. The common elements will therefore end up with two tags on them. If I then delete the elements with the tag "bars1", only the tag "bars2" will remain".  

At the moment, each external software will likely require a different solution to attach those tags to the objects. If the software doesn't provide any solution to group objects or tag them, most of them provide a _Name_ that can be used to save both the BHoM name of the object followed by the tags. The convention we are using for that is "Name __Tags__:tag1_/_tag2_/_tag3" for an object that has 3 tags attached to it. This is obviously a bit of a hack and will be replaced by a more permanent solution when databases (i.e. Mongo) become more mainstream as a workflow. Tags will then be stored on a database along with other relevant information such as object's history every time an object is being pushed to any adapter.  


# How the Adapter Actions work

Now that we have covered all the basics, we can go in more detail for all of the adapter Actions.

## The CRUD paradigm

There is a whole series of issues that the BHoM takes care of behind the curtains. For example, the BHoM checks for whether an object has been created already in the connected software, for ID duplication, if a certain action is allowed, etc.

A very common **paradigm** that describes **all the possible action types** is [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete). This paradigm says that, regardless of the connection being made, the connection actions can be always categorized as:
* **C**reate
* **R**ead
* **U**pdate
* **D**elete

Let's do some first considerations on those actions:

- Read and Delete are quite self-explanatory; regardless of the context, they are usually quite straightforward to implement.  

- Create and Update, on the other hand, can sometimes overlap.

Let's consider for example the case where we are _pushing_ BHoM objects from Grasshopper to an external software. The first time those objects are pushed, we expect them to be *created* in the external software. The following times we expect the existing objects to be *updated* with the parameters specified in the new ones. 


## CRUD methods description

The CRUD methods are the actual methods have to be implemented in the specific Toolkits.
Their scope has to be kept strictly to a minimum, as explained below.


### Create
Create must take care only of Creating, or exporting, the objects.
Anything else is out of its scope. 

For example, a logic that takes care of checking whether some object already exists in the External model – and, based on that, decides whether to export or not – cannot sit in the Create method, but has rather to be included in the Push. 
This very case (checking existing object) is actually already covered by the Push logic, as we will see later.

The main point is: keep the Create simple. It will be called when appropriate by the Push, as we will see later.


### Read
The Read has to take care of importing objects from the outside program. There are many available overloads for the Read, all of them called as appropriate by the Pull, and also by the Push, as we will see later.

### Update
The Update has to take care of copying properties from from a new version of an object (typically, the one currently being Pushed) to an old version of an object (typically, the one that has been Read from the external model). 

The update will be called when appropriate by the Push, as we will see later.

### Delete
The Update has to take care of deleting an object from an external model.
The Delete is called when activating the Remove Adapter Action, or by the Push as we will see later.

#### Note: Deletion of objects with tag
By default, an object with multiple tags on it will not be deleted; it only will get that tag removed from itself.

This guaranties that elements created by other people/teams will not be damaged by your delete.



## Adapter actions: description in terms of CRUD

We can now fully understand the Adapter Actions, as we can draw the relationships with their backing CRUD methods.

### Push

The Push action is defined as follows:
```c#
 public virtual List<object> Push(IEnumerable<object> objects, string tag = "", PushType pushType = PushType.AdapterDefault, ActionConfig actionConfig = null)
```

This method Pushes input objects using different combinations of the CRUD methods depending on the PushType input. 

![image](https://user-images.githubusercontent.com/6352844/74738489-ec15cd80-524e-11ea-86a7-a3f68f35ec68.png)


The Push will either create, update or even delete some objects based on the category they fall in.

Let's look at the Venn diagram between the new objects being pushed and the objects with that tag already existing in the external software. 

[[/images/VennDiagram.png]]

The new objects that are not found in the software will simply be created. The objects that are both found in the new and the existing set will be replaced. Finally, the objects that are not found in the new set are simply deleted. Obviously, all objects without the matching tag will simply be ignored.

In practice, things are a bit more complicated since we also need to take care of merging objects that are the same even if they don't share a tag. This is why we provide a series of helper functions for the push so those implementing a new adapter don't have to solve this problem again. We will discuss this in details in the next section. The section after that will focus on what you need to do if you want to create your own adapter.

In this link below, you can find an extensive Flow Diagram that explains the whole Push.

[Push Action flow diagram](https://github.com/BHoM/BHoM_Adapter/files/4218880/191003-Adapter.workflows-PROPOSED_mergedALT2andALT1.1.-cleaned.pdf)


### Pull

The Pull action is defined as follows:
```c#
IEnumerable<object> Pull(IRequest request, Dictionary<string, string> config = null);
```

This is essentially a simple call to _Read_ and that grab all the objects corresponding to a query (`IRequest`). There is some additional logic related to technicalities, for instance how we deal with different IRequests and different object types (IBHoMObject vs IObjects vs IResults, etc).

![image](https://user-images.githubusercontent.com/6352844/74739504-def9de00-5250-11ea-807f-d38df3a8e4f1.png)


This method essentially provides a way to get objects from the external software based on a specific Request (which is essentially a query), as discussed in [its related section](#requests).

Note that the method returns a list of `object`, because the pulled objects are not necessarily BHoM objects (such as strings, numbers, but also any other type, really).


### Move

Move performs a Pull and then a Push. 

![image](https://user-images.githubusercontent.com/6352844/74739349-8de9ea00-5250-11ea-9812-32768f59a10a.png)


It's greatly helpful in converting a model from a software to another without having to load all the data in the UI (i.e., doing separately a Pull and then a Push), which would prove too computationally heavy for larger models.

![image](https://user-images.githubusercontent.com/6352844/74739474-cd183b00-5250-11ea-8954-e41200bf300c.png)



### Remove

The Remove action is defined as follows:
```c#
int Remove(IRequest request, ActionConfig config = null);
```

This method simply calls Delete. 

![image](https://user-images.githubusercontent.com/6352844/74739638-2a13f100-5251-11ea-89cb-1e9efd804efb.png)

You might find some Toolkits that, prior to calling Delete, add some logic to the Action, for example to deal with a particular input Request. 

The method returns the number of elements that have been removed from the external model.



### Execute

The Execute is defined as follows:

```c#
public virtual Output<List<object>, bool> Execute(IExecuteCommand command, ActionConfig actionConfig = null)
```

The _Execute_ method provides a way to ask your software to do things that are not covered by the other methods. A few possible cases are asking the tool to run some calculations, print a report, save,... A dictionary of parameters is also provided if needed. In the case of print for example, it might be the folder where the file needs to be saved and the name given to the file. 

The method returns _true_ if the command was executed successfully.




# How to Create Your Own Adapter?

In order to simplify the task of creating a new adapter we provide a template that you can use to give you a solid starting point. You can find more information on our [guide to build a **BHoM Toolkit**](The-BHoM-Toolkit).

# Notes

[^1]: Quoting [this very well written article about Scalability](https://blog.sarasarya.com/what-the-hell-is-scalable-code-anyway-f6626ad78227), we can say that Code scalability means "that if a new requirements come to you, in how much of a change, you can adapt to that requirement. The lesser the lines required, the more scalable the code is". 