## Editing individual repositories

Ok, so far until this point we have just worked though the setup steps required to make use of the organizational strucuture I wanted to cover in this document.

But how we should work with this structure?

To give a quick overview on this subject, lest simply edit the readme files one of the subfolders of inside that compose our full project.

So here we are going to start by opening the file **README.md** inside the **Assets** folder and change its content from

```md
# Project-Assets
```

to

```md
# Project-Assets

This repository contains all kind of non-code related files used as assets for this project.
```

The file what we are changing is the one tagged on the image below:
![alt text](vscode-5.png)

After making this change we should something like this on our **VsCode**:
![alt text](vscode-6.png)

This is a visual feedback to inform us that a file was changed on the **Assets** folder (which is also a git repository, and this is why we have this kind of feedback) and also to let us now that this changes is waiting for both stage, commit and push process, so our online repository can get updated to the new version.

So this is what we are going to do now. Commiting the change and pushing it to our **Github**. To do this we need to use the inegrated terminal to access the folder that contains the file(s) changed, which in this case is the Assets folder, using the command:

```powershell
cd Assets
```

To be sure that you are on the correct folder, you can use the command `git status` - this should show some resumed information about what files were changed, deleted or added to your folder if you are in the correct directory

![alt text](vscode-7.png)

or display a message saying that everything is up to date, like below, in case you are in a different folder than the one you chaged the files:
![alt text](vscode-8.png)

Assuming that we are on the correct folder, we just need to "go with the flow", which means stage, commit and push the changes, using the commands

```powershell
# staging the changes (can be done into two ways)
# 1. if you want to stage all the changes
git add .

# 2. if you want to stage changes on a single file
# replacing <file_name.ext> but the file and extention you want to add
git add <file_name.ext>

# commiting the changes
# replace <commit_message> by a small phrase that explain what you are commiting
git commit -m "<commit_message>"

# pushing the changes
git push

# or in single line command
# if we took my example as referene
git add README.md; git commit -m "Update README.md"; git push

```

If successful, this will return something similar to this on your terminal:

![alt text](vscode-9.png)

> [!note]
> Notice on the image above that the last line we have output points to the new commit reference. That line means that we moved from the commit **c236cbe** on main to the commit **87e9a26** (also on main)
> So now our **Assets** is in a different version than it was before and we need to update the reference on our main repository to this newly created commit.

<hr>

## Updating the Main project

At this point if we check our repositories on **Github** we'll see:

1. Our main repository is still pointing to the previous version of our **Assets** repository
   ![alt text](git-repo-commit-2.png)
1. Our **Assets** repository has a different version, if we inspect it
   ![alt text](git-repo-commit-3.png)
1. The alpha numeric code on the images above match the alpha numeric codes that we got as the output from executing the last commands (`git add`, `git commit` and `git push`) on our terminal

With those 3 pieces of this puzzle, we also need to commit the changes made to our main repository, because if we check now our editor we can see that even after we updated the README.md file (both on our local system and on the actual individual repository), the visual feedback of changes persists, but this time it's displayed next on the **folder name**, insdeat of the file name, like it was before:

| Before the commit on **Assets** | After the commit on **Assets** |
| ------------------------------- | ------------------------------ |
| ![alt text](vscode-10.png)      | ![alt text](vscode-11.png)     |

To fix that and update our main repository we are going to use (yet again) the terminal, by running the following commands:
<a id='commands'></a>

```powershell
# go back to the main folder
cd ..

# stage the changes for the repository references
git add .

# commit the changes for the repository references
git commit -m "Update .gitmodules"

# push the changes to the main repository
git push

# or alternatively in a single line
cd ..; git add .; git commit -m "Update .gitmodules"; git push
```

Which, if executed successfully will lead us to the following results:

1. On the terminal
   ![alt text](vscode-12.png)
1. On the online main repository
   |Before the commit on the **Main repository**|After the commit on the **Main repository**|
   |---|---|
   |![alt text](git-repo-submodules-before.png)|![alt text](git-repo-submodules-after.png)|

And with this we are all set and had an overview on how to work with this source control strucute model, using submodules!

If you change files on any of the subfolders of your Project, the whole process done here is required for the other folders

> [!tip]
> Try making changes on other files from the other folders as a personal challenge!

<hr>

## Removing unwanted submodules

Ok, this final section will cover the basic steps on how to remove submodules (in the easiest way as possible).

Take this submodules removal part as a workround for:

- Cases where you added wrong submodules to your project
- Cases where you don't want a subfolder from your project to be reference as a submodule

The process to remove unwanted submodules is done into few steps:

1. Edit the file **.gitmodules** in the main folder for your local machine, removing the part of code that references a subfolder as a submodule

```ini
# before
[submodule "Assets"]
	path = Assets
	url = https://github.com/vonschappler/Project-Assets.git
[submodule "Backend"]
	path = Backend
	url = https://github.com/vonschappler/Project-Backend.git
[submodule "Frontend"]
	path = Frontend
	url = https://github.com/vonschappler/Project-Frontend.git


# after
[submodule "Assets"]
	path = Assets
	url = https://github.com/vonschappler/Project-Assets.git
[submodule "Backend"]
	path = Backend
	url = https://github.com/vonschappler/Project-Backend.git
```

2. Edit the file config file inside the **.git** folder of the main project, also removing the parts of code to the submodule we wish to remove:

```ini
# before
[core]
	repositoryformatversion = 0
	filemode = false
	bare = false
	logallrefupdates = true
	symlinks = false
	ignorecase = true
[remote "origin"]
	url = https://github.com/vonschappler/Project.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
	remote = origin
	merge = refs/heads/main
[submodule "Assets"]
	url = https://github.com/vonschappler/Project-Assets.git
	active = true
[submodule "Backend"]
	url = https://github.com/vonschappler/Project-Backend.git
	active = true
[submodule "Frontend"]
	url = https://github.com/vonschappler/Project-Frontend.git
	active = true


# after
[core]
	repositoryformatversion = 0
	filemode = false
	bare = false
	logallrefupdates = true
	symlinks = false
	ignorecase = true
[remote "origin"]
	url = https://github.com/vonschappler/Project.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
	remote = origin
	merge = refs/heads/main
[submodule "Assets"]
	url = https://github.com/vonschappler/Project-Assets.git
	active = true
[submodule "Backend"]
	url = https://github.com/vonschappler/Project-Backend.git
	active = true

```

3. Create a file names `.gitignore` and add to that file the folder name that you removed from the submodules

```ini
# folders
Frontend
```

4. Stage, commit and push the changes to your **Main repository**, using the [already shown commands](#commands) - git add, git commit and git push

After this point you should have your main repository on Github showing something like this:

![alt text](vscode-13.png)

To fix that, one final command still needs to be used:

```powershell
git rm --cached Frontend
```

and the total removal from the **modules** folder inside the **.git** of the main folder:

| Before removal             | AfterRemoval               |
| -------------------------- | -------------------------- |
| ![alt text](vscode-14.png) | ![alt text](vscode-15.png) |

Finally, one last command is missing:

```powershell
git commit -m "Removed submodule Frontend"; git push
```

If you did everything correctly, you should see something like this on your terminal
![alt text](vscode-16.png)

like this on your main repository
![alt text](git-repo-submodule-remove.png)

and like this on your code editor
![alt text](vscode-17.png)

<hr>

## What if I want to have a submodule added back to my project?

All that is required is to delete the folder related to the submodule removed on the previous step and use the command ``git submodule add`` again, as we have seen before and removing it's reference from the **.gitignore** file that we created on the previous part of this document.

By doing that, we are basicaly going back to the begin of the this whole process, so we also need to state, commit and push the changes, as we have done so far:

```powershell
# these commands needs to be executed on the terminal, while in the main folder of the project
# adding the submodule (on my case)
git submodule add https://github.com/vonschappler/Project-Frontend.git Frontend

# staging the changes
git add .

# commiting the changes
git commit -m "Add Frontend as submodule"

# pushing the changes
git push
```

And with this I finish this document, which I hope will be of help to those who are looking for a "streamlined" way of managing big projects using **Github** and **Git modules**!