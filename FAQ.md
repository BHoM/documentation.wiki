## List of questions

- [What does it mean when a piece of code is _locked_? How do I lock code?](FAQ#what-does-it-mean-when-a-piece-of-code-is-locked-how-do-i-lock-code)
- [I am using Windows 10. Is anything different for me ?](FAQ#i-am-using-windows-10-is-anything-different-for-me-)

## What does it mean when a piece of code is _locked_? How do I lock code?

A piece of code is locked when it is being developed by someone else.
You can check if some code is locked if its related issue ( [How is an issue linked to a development branch?](How-do-I-add-new-code%3F) ) is mentioned in the [“In Progress” or “In Review”](https://github.com/orgs/BuroHappoldEngineering/projects/1) column of the [BuroHappoldEngineering](https://github.com/orgs/BuroHappoldEngineering/projects/1) _Project Board_.

You shouldn't touch code that is locked, until the current task ends or is archived.
If you urgently need that some new code to be pushed into the main stream - an important bug fix for example - reach out to the person assigned to the issue that is locking the code and speak to her/him.

Read the wiki pages on [naming conventions](Resolving-an-Issue#branch-naming-conventions) and [avoiding clashes](Working-Together-%E2%80%90-Avoiding-Clashes) for more information.

## I am using Windows 10. Is anything different for me ?

If you are using a computer which runs on windows 10, you might find that when you reference dlls in a project, the path of those will be pointing to your OneDrive folder. This will obviously lead to the issue that the code will not compile for other people. 

[[/images/Wikidllpath.PNG]]

If this id the case, re-referencing the dlls might not solve the issue and then you will have to manually edit that in the project folder. You do this by opening the project file (.csproj) in a text-editor and you will find some of the dlls being referenced as 

[[/images/notePad1.PNG]]

which you will have to replace by

[[/images/notePad2.PNG]]

Note that the path in visual studio will still be pointing to your OneDrive, but now the referencing will not create issues for others.
Do NOT FORGET TO COMMIT this changes!