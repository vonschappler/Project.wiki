Welcome to the PROJECT wiki!


1. What is PROJECT?
1. What is PROJECT for?
1. What Problem Does PROJECT Solve?
1. What Design Principles Underline PROJECT?
1. How Does PROJECT Accomplish its Goals?

# What is PROJECT?

The tutorial by von Schappler is designed to guide users on organizing a multi-phase GitHub project using submodules. It explains setting up individual repositories for different parts of a project (assets, backend, frontend) and linking them through a central repository for better management and clarity. The tutorial assumes users have basic knowledge of Git, GitHub, and CLI. It outlines the problem of disorganized repositories and proposes a solution using Git submodules, providing a structured method to maintain and reference related repositories efficiently.

# Setting Up PROJECT Structure

This section details the initial setup required for organizing a project using Git submodules. It covers creating a main project repository and separate repositories for different components (e.g., Assets, Backend, Frontend). The steps include creating and initializing these repositories on GitHub, cloning them locally, and then adding them as submodules to the main project. The setup process involves running commands like git submodule add to link the submodules and configuring the .gitmodules file to manage their paths and URLs. This organizational structure ensures that each component is independently version-controlled, making the project easier to manage and update.

# Working with the PROJECT's Structure

This section explains how to work within the established project structure, focusing on editing submodules and updating the main repository. It provides a walkthrough of editing a file (e.g., README.md in the Assets folder), committing changes, and pushing them to the submodule's repository. The next steps involve updating the main repository to reflect these changes, ensuring the references are current. The section also covers removing submodules by editing the .gitmodules and .git/config files, and updating the main repository accordingly. It concludes with instructions on re-adding submodules if needed, highlighting the flexibility and control provided by this structure.