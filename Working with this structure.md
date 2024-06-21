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

2. Edit the file config

2. Remove the submodule reference also from the folder **modules** as displayed below:
   |Before removing a submodule|After removing a submodule|
   |---|---|
   |![alt text](vscode-13.png)|![alt text](vscode-14.png)|
1. Create a file names `.gitignore` and add to that file the folder name that you removed from the submodules
```ini
# folders
Frontend
```
4. Stage, commit and push the changes to your **Main repository**, using the [already shown commands](#commands) - git add, git commit and git push


If you did everything correctly, you should see something like this on your terminal


and like this on your main repository


