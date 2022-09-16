# ⚡ Overview
Git is a code version control tool that allows us to collaborate on code together in a seamless and safe way. Git can be visualized as a working tree, where the main branch is the trunk and there are other smaller branches that come in and out of the trunk. This wiki will illustrate several commands and practices that may be used by developers in our workflow. **There are many ways to do the same task with git**, for instance, one may be able to merge with a command in the terminal locally, through the UI on the repository website, or through VSCode. **We will illustrate just a few ways to help get you started with the basic commands.**

## 💯 Common Commands

_**Initialize a repository with your desired project name:**_
```
git init [project-name]
```
_**Copy a repository, either locally or from a remote server:**_
```
# from a remote server
git clone username@host:/path/to/repository
# from a local directory
git clone /path/to/repository
```
_**Adding files for staging, done before committing:**_
```
# Add one file or directory 
git add [file-name]
# Add all changes in the directory
git add .
# Add all changes in the repository
git add -A
```
_**Commit the staged files:**_
```
git commit -m "Insert your commit message here"
```
_**Check your git status, displaying the list of changed files together with the files that are yet to be staged or committed.:**_
```
git status
```
_**Check your current branch:**_
```
git branch
```
_**Switch to a new branch:**_
```
git checkout [branch-name]
```
_**Create a new branch off the branch you are currently on:**_
```
git checkout -b [new-branch-name]
```
_**Pushing to the remote origin:**_
```
# To push an existing branch
git push
# To push to a new branch that does not exist remotely
git push origin [new-branch-name]
```

## 🌟 Common Flows and Best Practices
* Starting Out: initialize the expo template using the expo command, pushing and setting upstream for a new repo. Or cloning another repo locally, setting the upstream branch.
* add, commit, push: talk about general rules about how much you should commit. This is for pushing by the end of everyday
* Branching and setting upstream branch: 
*


## Resources
* [Cheat Sheet Reference](https://www.hostinger.com/tutorials/basic-git-commands)