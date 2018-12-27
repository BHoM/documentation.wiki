Below you will find some theory and overview of the main concepts behind the BHoM Adapter.

To get started quickly see [here](BH.Adapter-%E2%80%90-Linking-to-Commercial-Software) for cheat sheet for building a new adapter based on our BHoM template.

# Main Concepts

## The Adapter Interface

Regardless of the software being linked, the types of action necessary to interact with it always fall in the same categories (generally referred to as [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)):
* Create
* Read
* Update
* Delete

Read and Delete are well defined operations and quite straightforward to implement. Create and Update, on the other hand, can sometimes overlap. Let's consider for example the case where we are _pushing_ BHoM objects from Grasshopper to an external software. The first time those objects are pushed, we expect them to be created in the external software. The following times we expect the existing objects to be updated/replaced by the new ones. Clearly, we don't want to re-wire everything after the first push in Grasshopper so we are now plugged to an _update_ component instead of a _create_ one.  

If we put _Delete_ aside for a moment, an alternative paradigm to consider is I/O. This one is nothing more than a simple interface of type Push vs Pull, Write vs Read, To vs From, however you want to call it. This is what we used in BHoM 1.0. While this is sufficient in a lot of cases, it doesn't always leave the user with enough control on what is going on.

We settled for an intermediate solution:
* **Push**: this covers both Create and Replace. If objects don't exist yet, they are created, if they do, they are being replaced. It will also handle the case where the number of objects changes between pushes. This is by far the most complicated operation so it will be presented in more details later.
* **Pull**: This is equivalent to _Read_ and simply grab all the objects corresponding to a query.
* **UpdateProperty**: Instead of replacing/modifying entire objects, this will update one of their property with a new value.
* **Delete**: This will delete all the objects that match a specific filter.
* **Execute**: This is used to ask the external software to execute a specific command such as _Run_.

 Let's finally look at how this translates into C# code:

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

        public virtual IEnumerable<object> Pull(IQuery query, Dictionary<string, object> config = null) {...}

        public virtual int UpdateProperty(FilterQuery filter, string property, object newValue, Dictionary<string, object> config = null) {...}

        public virtual int Delete(FilterQuery filter, Dictionary<string, object> config = null) {...}

        public virtual bool Execute(string command, Dictionary<string, object> parameters = null, Dictionary<string, object> config = null) {...}

        /***************************************************/

        ....
    }
}
```  

There is quite a few important concepts there so we will go through them the one by one.

## Important note

The interface of the Adapter is currently being reviewed. The key difference from what is presented here is the replacement of the Dictionaries for config (all methods) and parameters (for Execute method) with type strong representations. This will allow for a more explicit user interface instead of leaving the user guessing what the config/parameters dictionary keys could be. 

The ErrorLog property will also be removed in favour of the more general error logging system provided by the reflection engine. 

Finally, we are also looking into using a type strong solution for storing the data related to external objects (e.g. Revit object ids) instead of the basic use of CustomData.

The point above are very niche though and should only require very little change in your adapter once implemented.

## Data Tags

When objects are pushed, it is important to have a way to know which objects they are replacing (if any). If the number of objects changes between pushes, you cannot rely on unique identifiers or other solutions that match the objects one-to-one. The problem is especially clear when you are pushing less objects than the last push. Attaching a unique tag to all the objects being pushed as a group is a lightweight and flexible way to find those objects later. For those using D3.js, it is equivalent to attaching a class to html elements. For those using Mongo or Flux, this is similar to the concept of key. 

Keep in mind that some objects might end up with multiple tags. For example, if I push a set of bars to a structural analysis software with the tag "bars1", everything that those bars need to be fully defined will be pushed as well (i.e. the nodes, section properties, materials,...). Let's say I now push another set of bars corresponding to an adjacent part of the building with the tag "bars2", it might be that some of the nodes, section properties and materials will be common between those two groups. The common elements will therefore end up with two tags on them. If I then delete the elements with the tag "bars1", only the tag "bars2" will remain".  

At the moment, each external software will likely require a different solution to attach those tags to the objects. If the software doesn't provide any solution to group objects or tag them, most of them provide a _Name_ that can be used to save both the BHoM name of the object followed by the tags. The convention we are using for that is "Name __Tags__:tag1_/_tag2_/_tag3" for an object that has 3 tags attached to it. This is obviously a bit of a hack and will be replaced by a more permanent solution when databases (i.e. Mongo) become more mainstream as a workflow. Tags will then be stored on a database along with other relevant information such as object's history every time an object is being pushed to any adapter.  


## Queries

Queries are used to define the results you want to receive from the external software. Those can range from simple filters to define the object you want to be sent, to elaborated ones where you are asking the external tool to run a series of complex data manipulation and calculation before sending you the result. For those that use Mongo already, you might have noticed how much faster and convenient it is to let the database do the work for you instead doing that in Grasshopper. It also speeds up the data transfer in cases where the result is small in bytes but involves a lot of data to be calculated.

For most of the adapters though, the queries will probably be kept to their simplest form: The filter query. The most common one will probably be the one where you want to select all the object of a specific type and with a given tag.


## Config

The config parameters are there in case your adapter provides extra options to the user. Most of the adapters will probably not need this so this is an optional parameter by default.


# The Adapter's Methods
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
## Execute

The execute method is defined as follows:

```c#
bool Execute(string command, Dictionary<string, object> parameters = null, Dictionary<string, string> config = null);
```

The _Execute_ method provides a way to ask your software to do things that are not covered by the other methods. A few possible cases are asking the tool to run some calculations, print a report, save,... A dictionary of parameters is also provided if needed. In the case of print for example, it might be the folder where the file needs to be saved and the name given to the file. 

The method returns _true_ if the command was executed successfully.


## Delete

The delete method is defined as follows:
```c#
int Delete(FilterQuery filter, Dictionary<string, string> config = null);
```

This method deletes every object that matches the filter. As discuss earlier, a frequent filter will be the type of object (i.e. BHoM object class) and the tag used to push it. Keep in mind that an object with multiple tags on it will only see that tag removed from it but will not be deleted until the tag provided by the filter is the only one on the object. This guaranties that elements created by other people/teams will not be damaged by your delete.

The method return the number of elements that have been deleted.


## UpdateProperty

The update method is defined as follows:
```c#
int UpdateProperty(FilterQuery filter, string property, object newValue, Dictionary<string, string> config = null);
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


## Pull

The pull method is defined as follows:
```c#
IEnumerable<object> Pull(IQuery query, Dictionary<string, string> config = null);
```

This method provides a way to query objects from the external software. As discussed in the section on Queries, the query can be quite complex although it will generally be a simple `FilterQuery`. For the case of complex queries that need to be executed batched together without returning intermediate results, you can also use a `BatchQuery`. The obvious user case is when the adapter is providing a link to a database such as Mongo. For example you could ask Mongo to select a group of objects matching a specific filter, extract a specific property out of each of them and then return the average value of that property. For those implementing adapters, don't panic, we don't expect you to provide more than the basic pull of object matching a filter for type and tag.

The method returns the list of objects generated by the query. Those objects could be BHoM object but could also be a list of property values that are not necessarily BHoM object (such as strings, numbers,...).


## Push

The push method is defined as follows:
```c#
List<IObject> Push(IEnumerable<IObject> objects, string tag = "", Dictionary<string, string> config = null);
```

This method pushes the list of objects provided by the first parameter and attaches a tag to them. As discussed above, the Push will actually either create, replace, update or even delete some objects based on the category they fall in.

Let's look at the Venn diagram between the new objects being pushed and the objects with that tag already existing in the external software. 

[[/images/VennDiagram.png]]

The new objects that are not found in the software will simply be created. The objects that are both found in the new and the existing set will be replaced. Finally, the objects that are not found in the new set are simply deleted. Obviously, all objects without the matching tag will simply be ignored.

In practice, things are a bit more complicated since we also need to take care of merging objects that are the same even if they don't share a tag. This is why we provide a series of helper functions for the push so those implementing a new adapter don't have to solve this problem again. We will discuss this in details in the next section. The section after that will focus on what you need to do if you want to create your own adapter.

## The Methods You Actually Have to Implement

OK, so all that might look like a lot of work to implement, especially the Push method. Thankfully the abstract BHoMAdapter class provided in the BHoMAdapter repo already implement all the methods above (to the exception of `Execute`). You are left with only three methods to define yourself (as a minimum):

```c#
bool Create<T>(IEnumerable<T> objects, bool replaceAll = false) where T : IObject;

IEnumerable<IBHoMObject> Read(Type type, IList ids);

int Delete(Type type, IEnumerable<object> ids);
```

Those will be called by the methods presented previously so you can focus on what makes you adapter unique instead of worrying about handling complex interoperability situations. You will notice that the interface methods (i.e. Push, Pull,...) are all virtual though so you are still free to replace them if the default behaviour doesn't match your needs. You can find more details about how to implement the three methods above [here](BH.Adapter-%E2%80%90-Linking-to-Commercial-Software#b-implementing-the-core-methods).

The only other thing that every adapter will need is converter between BHoM objects and the definitions used by the software your are connecting to. Those converters will have to be defined in the Engine section of your toolkit though and will have to follow [its conventions](BH.Engine-‐-Create-New-Algorithms). 

# How to Create Your Own Adapter?

In order to simplify the task of creating a new adapter we provide a template that you can use to give you a solid starting point. You can find more information about [here](BH.Adapter-%E2%80%90-Linking-to-Commercial-Software).