
After covering the basics in [Introduction to BHoM_Adapter](https://github.com/BHoM/documentation/wiki/Introduction-to-the-BHoM_Adapter), we can now better explain the Adapter Actions.

After reading this you should be all set to [develop your own Toolkit](https://github.com/BHoM/documentation/wiki/Adapter-Actions#how-to-create-your-own-adapter).

<br/>

> ### :warning: Note :warning:
> Before reading this page, make sure you have read the [Introduction to BHoM_Adapter](https://github.com/BHoM/documentation/wiki/Introduction-to-the-BHoM_Adapter).

<br/>

___________________________________________________________________

<br/>

## Contents
<!-- Start Document Outline -->

* [How the Adapter Actions work](#how-the-adapter-actions-work)
	* [The CRUD paradigm](#the-crud-paradigm)
	* [CRUD methods description](#crud-methods-description)
		* [Create](#create)
		* [Read](#read)
		* [Update](#update)
		* [Delete](#delete)
	* [Adapter actions: description in terms of CRUD](#adapter-actions-description-in-terms-of-crud)
		* [Push](#push)
		* [Pull](#pull)
		* [Move](#move)
		* [Remove](#remove)
		* [Execute](#execute)
* [Next step: how to Create Your Own Adapter?](#how-to-create-your-own-adapter)

<!-- End Document Outline -->

<br/>

___________________________________________________________________

<br/>

# How the Adapter Actions work
As we've seen, the Adapter Actions are backed by what we call *CRUD* methods. Let's see what that means.

## The CRUD paradigm
A very common **paradigm** that describes **all the possible action types** is [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete). This paradigm says that, regardless of the connection being made, the connector actions can be always categorised as:
* **C**reate = add new entries
* **R**ead = retrieve, search, or view existing entries
* **U**pdate = edit existing entries
* **D**elete = deactivate, or remove existing entries

Some initial considerations:

- Read and Delete are quite self-explanatory; regardless of the context, they are usually quite straightforward to implement.  

- Create and Update, on the other hand, can sometimes overlap, depending on the interface we have at our disposal (generally, the external software API can be limiting in that regard).

- Exposing directly these methods would make the User Experience quite complicated. Imagine having to split the various objects composing your model into the objects that need to be `Create`d, the ones that needs to be `Update`d, and so on. Not nice. 

We need something simpler from an UI perspective, while retaining the advantages of CRUD - namely, their limited scope makes them simple to implement.

The answer is **the Adapter Actions: they take care of calling the `CRUD` methods in the most appropriate way** for both the user and the developer.

### An example: the Push Action
Let's consider for example the case where we are _pushing_ BHoM objects from Grasshopper to an external software.  
The first time those objects are `Push`ed, we expect them to be `Create`d in the external software.  
The following times, we expect the existing objects to be `Update`d with the parameters specified in the new ones. 

> ### In detail: Why the "Actions-CRUD" paradigm?
> This paradigm allows us to _extend_ the capabilities of the CRUD methods alone, while keeping the User Experience as simple as possible; it does so mainly through the **Push**. The Push, in fact, can take care for the user of doing `Create` or `Update` or `Delete` when most appropriate – based on the objects that have been `Read` from the external model.
>
> The rest of the Adapter Actions mostly have a 1:1 correspondence with the backing CRUD methods; for example, Pull calls `Read`, but its scope can be expanded to do something in addition to only Reading. This way, `Read` is "action-agnostic", and can be used from other Adapter Actions (most notably, the Push). You write `Read` once, and you can use it in two different actions!

> ### Side note: Why using five different Actions (Push, Pull, Move, Remove, Execute)...
> **... and not something simpler, like "Export" and "Import"?**  
> **... or just exposing the CRUD methods?**  
> The reason is that the methods available to the user need to cover all possible use cases, while being simple to use.
> We could have limited the Adapter Actions to only Push and Pull – that does in fact correspond to Export and Import, and are the most commonly used – but that would have left out some of the functionality that you can obtain with the CRUD methods (for example, the Deletion).
>
> On the other hand, exposing directly the CRUD methods would not satisfy the criteria of simplicity of use for the User.
> Imagine having to Read an external model, then having manually to divide the objects in the ones to be `Update`d, the ones to be `Delete`d, then separately calling `Create` for the new ones you just added... Not really simple! The Push takes care of that instead.

> ### Side note: Other advantages of the "Actions-CRUD" paradigm
> We've explained how this paradigm allows us to cover all possible use cases while being simple from an User perspective. In addition, it allows us to:
> 1) ensure consistency across the many, different implementations of the BHoM_Adapter in different Toolkits and contexts, therefore:
> 2) ensuring consistency from the User perspective (all UIs have the same Adapter Actions, backed by different CRUD methods)
> 3) maximise [code scalability](https://stackoverflow.com/a/9420039/3873799)
> 4) Ease of development – learn once, implement everywhere


## Adapter actions: complete description

We can now fully understand the Adapter Actions, complete of their relationships with their backing CRUD methods.

### Push

The Push action is defined as follows:
```c#
 public virtual List<object> Push(IEnumerable<object> objects, string tag = "", PushType pushType = PushType.AdapterDefault, ActionConfig actionConfig = null)
```

This method exports the objects using different combinations of the CRUD methods as appropriate, depending on the `PushType` input. 

![image](https://user-images.githubusercontent.com/6352844/74738489-ec15cd80-524e-11ea-86a7-a3f68f35ec68.png)


The Push will either create, update or even delete some objects based on the category they fall in.

Let's look at the Venn diagram between the new objects being pushed and the objects with that tag already existing in the external software. 

[[/images/VennDiagram.png]]

The new objects that are not found in the software will simply be created. The objects that are both found in the new and the existing set will be replaced (= `Update`d). Finally, the objects that are not found in the new set are simply deleted. All objects without the matching tag will be ignored.

You can find more info on Tags in their related section of the [Adapter Actions - Advanced parameters](https://github.com/BHoM/documentation/wiki/Adapter-Actions---advanced-parameters) wiki page.

In practice, things are a bit complicated, since we also need to take care of merging objects that are the same even if they don't share a tag. This is why we provide a series of helper functions for the push so those implementing a new adapter don't have to solve this problem again. Since a picture is worth a thousand words, to explain this we provide a complete flow diagram of the Push below.

#### Complete flow diagram of the Push

If you click on the image below you can find an extensive Flow Diagram that explains the whole Push.

<a href="https://github.com/BHoM/BHoM_Adapter/files/4218880/191003-Adapter.workflows-PROPOSED_mergedALT2andALT1.1.-cleaned.pdf">
<img src="https://user-images.githubusercontent.com/6352844/74760173-ea113600-5271-11ea-90c6-7e4f8302b79e.png">
</a>

### Pull

The Pull action is defined as follows:
```c#
public virtual IEnumerable<object> Pull(IRequest request, PullType pullType = PullType.AdapterDefault, ActionConfig actionConfig = null)
```

This Action has a more 1:1 correspondence with the backing CRUD method: it is essentially a simple call to _Read_ that grabs all the objects corresponding to the specified `IRequest` (which is, essentially, simply a query).  
There is some additional logic related to technicalities, for instance how we deal with different IRequests and different object types (IBHoMObject vs IObjects vs IResults, etc).

![image](https://user-images.githubusercontent.com/6352844/74739504-def9de00-5250-11ea-807f-d38df3a8e4f1.png)


You can find more info on Requests in their related section of the [Adapter Actions - Advanced parameters](https://github.com/BHoM/documentation/wiki/Adapter-Actions---advanced-parameters) wiki page.

Note that the method returns a list of `object`, because the pulled objects must not necessarily be limited to BHoM objects (you can import any other class/type, also from different Object Models).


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




# Next steps: Create Your Own Adapter

Read on our [guide to build a **BHoM Toolkit**](https://github.com/BHoM/documentation/wiki/The-BHoM-Toolkit).

