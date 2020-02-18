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

