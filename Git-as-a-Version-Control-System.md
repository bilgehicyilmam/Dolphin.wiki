# What is Git?

Git is a free and open-sourced distributed version control system that records the entire version history of the software development process. It saves the changes made to the project as a new version, so it allows us to check out all the versions of the project files. It allows keeping track of versions of code, undoing any changes, and collaborate with other people.

Since it's a distributed version control system, the history of the project is not saved in a central place. It can be reached from all developer's computers, allowing them to make changes or check out the full history of the project.

Version control system records every modification on the code in a database so that developers can compare earlier versions and return the source code to the original state. That's why it is quite helpful to fix the mistakes in the code. Besides, it is possible to see the person who started an issue, or who made changes to code.

It is extremely helpful in software development since it provides backups for the code. It ensures efficiency and agility in the development process.

# Git Terminology

**1. Repository**

It is a path that holds entire data of the project files, such as a detailed explanation of the repository or changes made to the project. It can be considered as a folder of the specific project. Each project has its own repository.

**2. Branch**

Branches are used to create separate lines of development. A branch involves different versions of a repository, which separates from the main version of the product. A Git project can have multiple branches. By default, Git has a master branch. Different branches are usually created to develop a new feature. When the actual version of the software product is in progress, changes on code can be made on separate branches without interfering with the main branch.

**3. Master**

The default branch for development. Whenever a git repository is created, a branch named "master" is created and becomes the active branch.

**4. Commit**

The commit ensures to save the changes made in the local repository.

**5. Pull**

Git pull is used to fetch changes from the remote repository to a local repository on a local computer. Pull request gets the updates and merge with the local repository.

**6. Push**

Git push means transferring the content of a local repository to a remote repository. When changes are pushed to a repository, a branch is updated with the changes made.

**7. Head**

It's a pointer that points to the latest commit in the branch.

**8. Clone**

It's for creating the instance of the complete repository. Users can perform many operations with this local repository and commits to a remote repository.

**9. Stashes**

Git stash allows switching branches without committing unfinished changes on the current branch. If the stash command is executed, the change is still in progress, and continue to work on it later.

**10. Merge**

Merging is transferring the content of one branch (version 1) into another single branch (version 2). After merging, while version 1 remains the same, version 2 is changed.

# Basic Git Commands

`git init` creates a new empty repository.

`git config` configures the author's name and email address to be used with commits.

`git clone` creates a working copy of a local repository.

`git add` is used to add one or more files in the working directory to the staging area.

`git commit` is used to save changes to the local repository.

`git status` lists the files that are changed and those will be added or committed.

`git push` is used to transfer the content of a local repository into a remote repository.

`git pull` is used to fetch and combine the changes made in a remote repository into the working directory.

`git branch` shows available branches in the repository.

`git merge` combines two separate branches.

`git log`  is used to see the repository’s history by listing certain commit’s details.

`git reset` resets the index and the working directory to the last git commit’s state.

`git stash` temporarily saves the changes that are not ready to be committed.

`git show`  is used to view information about any git object.

`git fetch` fetches all objects from the remote repository that don’t currently reside in the local working directory.

`git rebase` is used to apply certain changes from one branch to another.

# Git Branching
### 1. git branch
Besides the master branch, we can create new branches to work on a new module or feature. Changes in the new branch won't have any effect until the merge operation. We can use this command to list branches: 

```git branch```

### 2. branching overview
When we create a branch on a repository, new branch has all commits of master branch. It may also have new commits which master does not have. To create a new branch ```git branch new_branch```. The branch name should be parallel with the purpose of the branch. Also, branch name cannot contain whitespace. But, it can have dash and underscore symbols:

* ~~git branch new branch~~
* git branch newbranch
* git branch new_branch
* git branch new-branch

### 3. git checkout
After creating a new branch, next command is probably ```git checkout new_branch```. After checkout, new changes have no impact on the master branch.

### 4. commit on the new branch
After switching to new branch, all commands are the same such as ```git add filename``` or ```git commit -m "Commit Message"```

### 5. git merge
If we are ready to include all changes to the master branch, the command is:

```git merge branch_name ```

Keep in mind:
* Our purpose is to update the master branch with new changes
* New branch is a giver branch, it means new changes come from this branch.
* Master is receiver because it takes new changes

### 6. merge conflict
If there is no change in master, the merge operation will be successful. But, if the master has been changed, the merge operation will fail. In other words,  if we made a commit on master before merging two branches, the merge operation will fail. Git cannot read our minds about which changes we want to keep since both of them are new changes.

In case there is a conflict, git adds changes of master and branch. That is, all changes are kept in the format below. From that point, we solve conflict by deleting manually lines and deleting all of Git's special markings like ```<<<<<<<< HEAD```, ```========```, or ```>>>>>>> new_branch``` 

```
<<<<<<< HEAD
master version of line
=======
branch version of line
>>>>>>> new_branch
```

### 7. delete branch
For a git branch, end goal is to merge that feature into the master branch. After the final merge, we can delete this branch since it has completed its mission. The command is:

```delete branch -d branch_name```

Also there is a difference between -d and -D To [see](https://stackoverflow.com/questions/31185519/what-is-the-difference-between-using-d-and-d-when-deleting-a-branch-in-git#:~:text=2%20Answers&text=git%20branch%20%2Dd%20is%20for,even%20if%20it's%20not%20merged.)

### 8. generalizations
Git branch workflow commands:

- `git branch`: Lists all branches
- `git branch branch_name`: Creates a new branch
- `git checkout branch_name`: Used to switch to a branch
- `git merge branch_name`: Used to join one branch to another
- `git branch -d branch_name`: Deletes the branch

# Git Teamwork
### 1. The remote
To be able to work with others on a project, we need:
* A complete copy of the project on our own computer.
* A way to see changes for each file.

This is where remotes come to help. A _remote_ is a shared Git repository 
which makes it possible to work on the same project from different locations. 
Collaborators can work independently and can apply changes to the shared 
repository.

### 2. Cloning a remote

```git clone remote_location clone_name```

The first step is cloning the remote repository with this command. ```remote_location``` can be a web address or file location. ```clone_name``` new folder name for our computer.

### 3. Show remote details

 ```git remote -v``` 

On the output below, the ```origin``` is an automatic name to represent this repository, and we have an option to change.

```
origin  https://github.com/HBilge/Dolphin.wiki.git (fetch)
origin  https://github.com/HBilge/Dolphin.wiki.git (push)
```

### 4. git fetch
After cloning a repository, another team member may change the remote repository. 
An easy way to get changes is the fetch command.

```git fetch```

It brings changes to your computer, but not make any merge operation.

### 5. git merge
In the situation above, there are two important branches to consider: 
first is _origin/master_ second is the local _master_. By using fetch command we bring changes from the origin/master to our local master, but changes have not been applied yet. As a  normal merge operation, we integrate origin's master branch into our local master with:

```git merge origin/master```

### 6.Git Workflow
The Git Workflow typically follows this order:

1. Fetch and merge from remote
2. Create a branch to work on a new feature
3. Commit new features
4. Fetch and merge from remote to prevent conflicts
5. Push your branch to the remote

Steps 1 and 4 are not an obligation, but these steps prevent conflicts.

### 7. git push
In the push step, we send the new branch to the remote repository. In this way, other team members can review the new feature. They can see the branch and merge our work with the master. On the other hand, we can use the push command in other ways, in this perspective we have followed an order to be able to follow a typical order. Code:

```git push origin your_branch_name```

### 8. Generalizations
A _remote_ is a shared Git repository. In our case, we are using Github.
The _Git Collaborative Workflow_ are steps to work on a repository with a team in a smooth way.

Also commands:
* ```git clone```
* ```git remote -v```
* ```git fetch```
* ```git merge origin/master```
* ```git push origin your_branch_name```

# Git Rebase

There are two schools of thoughts for branches that take times to complete:
- Some teams prefer to use `git pull` (`pull `= `fetch `+ `merge `on master) command before merging. 
- This is a solution for branches that take a long time to complete. In doing so, we can work with the up-to-date master with our local branch:
- Source: https://gist.github.com/blackfalcon/8428401

![image](https://user-images.githubusercontent.com/25805267/102694483-6974ea80-4232-11eb-9e36-4dc23db2f400.png)


