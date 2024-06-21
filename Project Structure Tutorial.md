## Introduction

Before I begin with the real content of this document, **IT'S IMPORTANT** to mention that if you have any intentions to follow this small tutorial, you have at least:

1. Git installed on your machine - this can be done following the [instalation](https://git-scm.com/downloads) for your own operational system
1. Basic knowledge on how **CLI** works - I won't teach how CLI works (specially because each Operational system has a different way of working when dealing with terminals/shells)
1. Basic knowledge on some Git/Github specific terminology - I won't explain any terms here - for any specific terms used that you don't understand check the appropriated documentation, as listed [here](./External-Resources) or anything about "**git anathomy**"
1. Basic knowledge on Git and Github

> [!note]
> Any CLI commands added to this document were created following **Windows Powershell** standards - small changes may be necessary on them if you are using a different terminal. Also keep in mind that my code editor of choice is **VsCode** so any screenshots displayed here are from this code editor - so a few things may be different on your UI, depending both on code editor if your choice and extensions installed!

<hr>

## Motivation

The idea of creating this tutorial was given by [@mazal](https://github.com/mazal) after a quick conversation about how to organize a GitHub project.

We were talking about this on a **community Discord Server** and then we moved to a screen share session where I've provided @mazzal a quick overview on how I organize my Git repositories.

<hr>

## Quick Overveiw

Below I'll just name a few things that would allow us to understand the terminology that I'm going to use on this documentation

1. **Git** - a source control system where you can track, revert, and commit changes to your folders/files
1. **Repository** - a folder which is being **tracked** by **Git** (this one can be created locally - your own computer) or online
1. **GitHub** - one of the various online Git hosting providers, where you can save (push) the files of your repository.

<hr>

## The Problem vs. The Solution

Our problem resides on the fact that most of the times we can be unsure on how to organize our personal/organizational repositories.

It's a fact that everyone's way of organizing things is different, so I'm not here to impose anything, but suggest a method of organzition, based on the methods that I use.

Let's now assume that (as an example) we are working on a project which required three different parts of development: **assets acquisition and creation** (images, references, design prototypes, and any other graphical resources created or collected as part of the "pre-production"state); **creation of a backend server/application** (using any backend technology that we want); and **creation of a frontend server/application** (which should be like for example an website that connects to that backend, also using any technology we want).

> [!note]
> For this document I won't cover the process of creating any of the things mentioned above - the whole idea is to simply provide what I consider the "optimal model" for working with projects that require multiple phases/stages of development.

In a normal scenario, it would be (or at least I would assume it would be) logical to organize this project into the following folder structure:

```dos
Project
|─── Assets
|   |─── asset_file1.ext
|   |─── asset_file2.ext
|   └─── ...
|─── Backend
|   |─── backend_file1.ext
|   |─── backend_file2.ext
|   └─── ...
└─── Frontend
    |─── frontend_file1.ext
    |─── frontend_file2.ext
    └─── ...
```

So, looking that the folder structure above, the question that comes into mind is: "**How to organize this using Git while hosting everything on our Github in a "nice way"?**" - and this is, then, the problem I am going to provide a possible solution - or at least the solution that I use and found most effective for these situations.

### Breaking down the problem and converting into the solution

To understand a bit about this "so called **nice way**" to answer this question, lets keep in mind some important concepts/naming that I'll use in this document:

- **Individual Repositories**: those are the respositories that **I** create for storing the parts of the project and or other repositories which may or may not have any co-relation among them
- **Main Projects Repositories** - repositories created to "host" a collection of repositories which have some kind of relationship between them
- **Sub-projects / submodules** - references created between the **Main Project Repositories** and the Individual repositories which are correlated to the same project

> [!important]
> The use of **submodules** for naming follows the oficial naming used by Git when working with a repository inside another - which is basicaly the main key of this method - using submodules to manage repositories.

With these concepts/namings in mind, the solution I present is represented on the diagram below:

```mermaid
flowchart LR
%%{init:{'flowchart':{'nodeSpacing': 80 }}}%%
subgraph local["Main Project Folder
on Local Machine"]
  direction LR
  al
  bl
  fl
end
subgraph al["Assets"]
  direction LR
  ald("asset_file1.ext
    asset_file2.ext
    ...
")
end
subgraph bl["Backend"]
  direction LR
  bld("backend_file1.ext
    backend_file2.ext
    ...
")
end
subgraph fl["Frontend"]
  direction LR
    fld("frontend_file1.ext
    fronted_file2.ext
    ...
")
end
subgraph repos["Repositories List"]
  direction BT
  po
  ao
  bo
  fo
end
subgraph ao["Assets Repository"]
  direction LR
  aod("asset_file1.ext
    asset_file2.ext
    README.md
    ...
")
end
subgraph bo["Backend Repository"]
  direction LR
  bod("backend_file1.ext
    backend_file2.ext
    README.md
    ...
")
end
subgraph fo["Frontend Repository"]
  direction LR
  fod("frontend_file1.ext
    fronted_file2.ext
    README.md
    ...
")
end
subgraph po["Project Repository"]
  direction LR
  pod["See deatils to the left"]
end
subgraph online["Github"]
  direction LR
  repos
  main
end
subgraph main["Project Repository Details"]
  subgraph asm["Assets Submodule"]
    ar("Last commited and pushed
        id of Assets Repository")
  end
  subgraph bsm["Backend Submodule"]
    br("Last commited and pushed
        id of Backend Repository")
    end
  subgraph fsm["Frontend Submodule"]
    fr("Last commited and pushed
        id of Fronted Repository")
    end
    .gitmodules
    README.md
end
al--"pushes to"---ao
bl--"pushes to"---bo
fl--"pushes to"---fo
ao--references---asm
bo--references---bsm
fo--references---fr
po--is detailed by-->main
```

> [!note]
> This diagram is a simple overview of the method I'll discuss on the next section.

Before we proceed, let's break down the diagram by "linking" the items represented there with some of the terminology that we'll require for this document.

1. For each folder of our folder strtucture we need an individual repository. Since we have the folders **Assets**, **Backend** and **Frontend**, we need a individual repository for them
1. Our **root folder** (the main project folder), also needs a repository for it - it's in this repository that we'll make the use of **submodules** to create the required links between the correlated repositories
1. On the details part of our diagram, we won't push the actual repository, but we will make use of a **special file created automatically by git - .gitmodules** (more about this later) to create the links.

   This repository will just store references to their "children repositories", just like the folders related to them are "children folders" for the project folder on our local machine

1. "**Pushes to**" makes relation to the push (upload) process responsible for sending the files to gitub
1. "**References**" indicates that the special file mentioned above will contain a reference to the indivudal repository and incorporate that reference as a link to the actual last pushed commit of each one of the individual repositories

<hr>

## What to do next?

Just proceed to the [next](./Appling-the-Solution) section of this document where I'll explain with as much detail as possible how to set up this structure on your **Github** and on your **Local machine**!
