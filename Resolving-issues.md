**ATTENTION** This article is incomplete

## Introduction

Open issues are reviewed weekly and the most critical ones are assigned to
specific people as part of their weekly tasks. That task of resolving an issue
is called a sprint. If you need more information on how those issues are being
created, check [this page](Submitting-an-Issue).

A person in charge of that issue will then create a new branch, write the code
necessary to solve that issue (with potentially multiple commits on that
branch) and then submit a **pull request** to merge that branch back to the
main development branch. This pull request will be reviewed by other developers
and the code on that branch will potentially be edited to match everyone's
satisfaction. The pull request will then be approved and the branch will be
merged with the main one. For more detailed explanations on the process, check
[this short guide](https://guides.github.com/introduction/flow/)

If you haven't already make sure you read [Using the SCRUM
Board](Using-the-SCRUM-Board) - it's easy!


## In short

1. Before you start, please be aware of the complexities of [parallel working] and
   review other activity on the repository.
2. Branch from `master` (see [branch naming convention])
3. Make changes to resolve issue, be mindful of [breaking changes]
4. Open a [Pull Request]
5. Cooperate with reviewer(s) to address any comments they raise

## Branch naming conventions

- In GitHub desktop, create a new branch by clicking on the button on the top
  left of the window. If you are modifying a _single project_, name that branch 

  _**ProjectName-IssueX-Description**_ where _**ProjectName**_ is the name of the
  Visual Studio project you will be working on and _**X**_ is the issue number. 

  If you will be modifying files across the _entire repo_ and not just on one VS
  project, then use 

  _**RepoName-IssueX-Description**_ where _**RepoName**_ is used instead of
  _**ProjectName**_.

  [[/images/Issues_NewBranch1.png]]

- You should see that your repo history has now switched to a new branch.

  [[/images/Issues_NewBranch2.png]]

- From there you are ready to work on your code. Any commit that you make will
  be on that new branch.


## Parallel working

Since multiple people may be working on the codebase at the same time please
remain aware of other branches on the same repository and keep an eye out for
potential conflicts between them, this is especially true of open Pull
Requests. If there are changes on parallel branches, and especially ones you
know will cause conflicts, there is no substitute to reaching out to the
author(s) of those changes and discussing the intent and goals behind yours and
theirs and aligning the best way to resolve them. You may find that one of you
may be making a change that will actually make the other's goals easier to
achieve or even unnecessary and save some work. Someone pausing development may
be the best resolution in some cases, in others continuing and dealing with the
conflicts later may be, and in others there could be refactoring work that
could be done now to save this effort being necessary.

Be sure to regularly fetch and check that your branch integrates cleanly with
`master`, if it does not please rectify these conflicts on your branch. See
[resolving conflicts].

Core Contributors are expected to resolve conflicts on their PRs in order to
have their PR accepted and merged. Maintainers should expect to assist external
contributors with this process or otherwise handle them at merge time.

## Breaking changes

A breaking change is one that will make your code incompatible with existing
uses of it. That could be a dependent project within the BHoM or a user's use
of it from one of the UIs. Any change to a Method's signature (name, parameter
types and return type) will be a breaking change, as is anything that changes
the method's contract, that is: the things that a method expects of its inputs,
even without changing their type, especially if the range of valid inputs is
being made narrower; what it returns, especially if the constraints placed on
its outputs are made looser; and any changes in side-effects. Custom data
entires on `BHoMObject`s may be considered part of a contract so changes to how
they are used should be considered breaking in most cases. Changes to a
Method's implementation that do not modify the expectations a user has on its
inputs or outputs are not breaking. Adding new methods is not breaking.

Breaking changes should be avoided, mitigated or postponed in order to align a
number of breaking changes into a new major release. Methods should be
deprecated instead of being removed and also instead of having their signatures
modified, this includes renaming. In the case of a need to rename a Method or
make a trivial change to its input or output types then you should create a new
method with the change, move the implementation into the new method, deprecate
the old one and have it forward to the new, e.g.


```cs
[DeprecatedAttribute(...)]
public static Point Misspelled(Vector a)
{
  return CorrectlySpelled(a);
}

public static Point CorrectlySpelled(Vector a)
{
  // do the thing
}

[DeprecatedAttribute(...)]
public static Line Foo(Vector a, Vector b)
{
  return Foo(a.ToPoint(), b.ToPoint());
}

public static Line Foo(Point a, Point b)
{
  // do something
}
```

[branch naming convention]: #branch-naming-conventions
[resolving conflicts]: Git-Tips#resolving-merge-conflics
[breaking changes]: #breaking-changes
[pull request]: #breaking-changes
[parallel working]: #parallel-working
