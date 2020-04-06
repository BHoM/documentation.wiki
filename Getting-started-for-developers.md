Welcome Developers! :rocket:

Here's a quick start guide. After reading this, you might want to head to the [Introduction to BHoM_Adapter](https://github.com/BHoM/documentation/wiki/Introduction-to-the-BHoM_Adapter), and then [create your own Toolkit](https://github.com/BHoM/documentation/wiki/The-BHoM-Toolkit).

<!-- Start Document Outline -->

* [Building BHoM from Source](#building-bhom-from-source)
	* [Mandatory base repos](#mandatory-base-repos-)
	* [Optional base repos](#optional-base-repos-)
	* [Toolkit repos](#toolkits-)

* [FAQ - common issues](#faq---common-issues)

<!-- End Document Outline -->

# Building BHoM from Source

Please follow the steps below:

1. Use **git `clone`** (or use [GitHub desktop](https://desktop.github.com/)) to download the repositories in the list below.
2. Use your preferred IDE to build the solutions **in the order as they appear below**. 
We recommend [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/).

> ### :triangular_flag_on_post: Note: Build order :triangular_flag_on_post:
> Choose, clone and build the repos in the order specified below.
>
> Once you have built everything you need, **you must re-build [BHoM_UI](https://github.com/BHoM/BHoM_UI)**.
> This is because _BHoM_UI triggers a process that distributes all compiled dlls in the right UI folders_.
>
> This means that _**every time you change your code and recompile a Toolkit, you have to recompile also BHoM_UI for the changes to appear in your UI of choice**_ (be it Rhino, Dynamo, others).



## Mandatory _base_ repos :red_circle: 

### Main repos
Compile **each of these, one after the other**:
- [BHoM](https://github.com/BHoM/BHoM)
- [BHoM_Engine](https://github.com/BHoM/BHoM_Engine)
- [Mongo_Toolkit](https://github.com/BHoM/Mongo_Toolkit)
- [BHoM_Adapter](https://github.com/BHoM/BHoM_Adapter) (one of the Projects there, "File_Adapter" requires Mongo_Toolkit; dependecy will be removed soon)
- [BHoM_UI](https://github.com/BHoM/BHoM_UI)
   
### User interface(s)
Compile **one or more of the following** - depending on the User interface software you want to use:
1. [Rhinoceros_Toolkit](https://github.com/BHoM/Rhinoceros_Toolkit) and then [Grasshopper_Toolkit](https://github.com/BHoM/Grasshopper_Toolkit) (requires Rhinoceros_Toolkit)
2. [Excel_Toolkit](https://github.com/BHoM/Grasshopper_Toolkit)
3. [Dynamo_Toolkit](https://github.com/BHoM/Dynamo_Toolkit)


**REMEMBER: after all this, whenever you do a change to any Toolkit, you must re-build BHoM_UI.** See :triangular_flag_on_post:[the note above](https://github.com/BHoM/documentation/wiki/Getting-started-for-developers/#triangular_flag_on_post-note-build-order-triangular_flag_on_post) :triangular_flag_on_post:.

The following repos are optional.

## Optional _base_ repos :large_blue_circle:
These repos are sometimes used as stand-alone, and sometimes are also referenced by other repos. 

You might find them useful 🚀 

- [BHoM_Datasets](https://github.com/BHoM/BHoM_Datasets) - makes Datasets available (some test scripts might be using them)
- [Socket_Toolkit](https://github.com/BHoM/Socket_Toolkit) - send messages through Sockets. Some toolkits use this.
- [Mongo_Toolkit](https://github.com/BHoM/Mongo_Toolkit) - database connection. Some toolkits use this.
- [Versioning_Toolkit](https://github.com/BHoM/Versioning_Toolkit) - allows retro-compatibility of components (auto upgrade to newest version).


## Toolkits :earth_africa:

Toolkits provide the connection to other software.

Clone and build any toolkit you want to use!

Some examples:

- For FEA analysis
   - [Robot_Toolkit](https://github.com/BHoM/Robot_Toolkit) (for students, Robot offers a free version)
   - [GSA_Toolkit](https://github.com/BHoM/GSA_Toolkit)
   - [ETABS_Toolkit](https://github.com/BHoM/ETABS_Toolkit)
   - Many others avaiable!
- Others:
   - [Speckle_Toolkit](https://github.com/BHoM/Speckle_Toolkit)

**REMEMBER: after all this, whenever you do a change to any Toolkit, you must re-build BHoM_UI.** See :triangular_flag_on_post:[the note above](https://github.com/BHoM/documentation/wiki/Getting-started-for-developers/#triangular_flag_on_post-note-build-order-triangular_flag_on_post) :triangular_flag_on_post:.

## :beginner: Pro tip - debugging and rebuild:beginner:

When developing a Toolkit, in order to reduce rebuild iterations, you might want to:
1. Rebuild your Toolkit
2. Rebuild BHoM_UI 
3. [Start Debugging your Toolkit with an UI application attached](https://user-images.githubusercontent.com/6352844/74458548-c91ba000-4e81-11ea-9590-cf37698b911a.png). 

The last step will fire up your UI application and you will be able to modify the code while debugging, on-the-fly (just press the `Pause` button in Visual Studio).

Note that _not all IDEs support this_ (notably, not the Express editions of Visual Studio – only the Community ones do).

An alternative that always works is, after steps 1 and 2 above, simply [fire up your UI application and attach to its process](https://docs.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2019#BKMK_Attach_to_a_running_process).
This way you will be able to follow code execution and check exceptions; however, this does not allow for code modification while debugging.

# FAQ - common issues
### My Toolkit/latest changes do not appear in Grasshopper/Dynamo/Excel/etc!
Have you :triangular_flag_on_post:[recompiled BHoM_UI](https://github.com/BHoM/documentation/wiki/Getting-started-for-developers/#triangular_flag_on_post-note-build-order-triangular_flag_on_post) :triangular_flag_on_post: ?

### I can't Rebuild the solution: `NuGet package(s) missing` error
Sometimes you might encounter [this error](https://user-images.githubusercontent.com/6352844/74666820-1e192800-519a-11ea-9c4e-340ea8cedbc9.png). Although Visual Studio "Rebuild All" command should take care of Restoring the NuGet packages for you, to solve this just run that manually. 

Right click the solution → `Restore NuGet Packages`.