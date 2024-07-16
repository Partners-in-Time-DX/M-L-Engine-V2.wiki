---
title: Git Tutorial
description: Guide on how to use Git
published: true
date: 2024-06-23T11:45:17.918Z
tags: 
editor: markdown
dateCreated: 2024-06-19T20:32:18.956Z
---

# Starters
To begin, ensure that you have the following requirements.
1. A Git related application (e.g. [**Git Bash**](https://git-scm.com/downloads)).
2. You have [**SSH keys**](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) setup for your Github account.

# Cloning the M&L Engine
1. The engine's codebase can be accessed through this [repository](https://github.com/Partners-in-Time-DX/M-L-Engine).
2. Hit the code dropdown button, click SSH, and copy the SSH url.
3. Open a Git Bash window.
4. Use the command "**git clone (Insert SSH URL here)**" 

> Ignore the brackets, just paste the URL after clone. This applies to all use of brackets near git commands in this guide.
{.is-info}


# Create a work branch
1. Open a Git Bash window in the M&L Engine directory by accessing it in File Explorer, right clicking, and clicking "**Open Git Bash here**".
2. Make sure your local repository is updated. Run **git fetch** to fetch all branches from origin, followed by a **git pull** command.
3. Use the command "**git checkout -b (insert branch name here)**" (Ensure that you are currently on the **main** branch before doing this). 

> Best naming convention would be to state what kind of task it is (e.g. **feature, fix**), as well as the tag associated with the task on Trello (e.g. **ML-10**), followed by a brief description of the task. An example branch name could be "**feature/ML-10-add-goomba**".
{.is-info}

4. Use the **"git push"** command to push your branch up to the online repository. You will be asked to set the branch upstream. Simply copy and run the upstream command provided.

# Add changes to your work branch
1. Make any changes you'd like on your branch.
2. Run the "**git add .**" command. The fullstop tells the command to add all changes made.
3. Run "**git commit -m "(Insert message here)"**"

> Make sure to surround your message with speech marks.

> It would be useful to add a tag to describe the change you're making, such as: **[Add]** for adding a new feature, **[Mod]** for making a change to an existing feature or function,or **[Fix]** for fixing a bug or issue.
{.is-info}

4. Run the "**git push**" command.

# Extra reading
- **Git Commands:** https://www.atlassian.com/git/glossary#commands
- **Git Documentation:** https://git-scm.com/doc
- **Git Tutorial for Beginners:** https://youtu.be/8JJ101D3knE?si=yQlXXqDSY8UJ4SdI

