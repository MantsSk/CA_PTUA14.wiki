# Version control systems 

## What are they?
Put it simply - it is software that allows you to version your code while working on it with as many people as you wish.

During the course we will be using the most popular - [`GitHub`](http://www.github.com/). 
Download `git bash`: [link](https://git-scm.com/downloads)

## What can we achieve with `git`? 🗺️ 

So what does the versioning mean? At any given time we can save current state of our code base, upload it,  go back to any previous version of our project, we can revert it into any stage and download any changes made by our colleagues. All the information is beautifully stored on [github](http://www.github.com/). Also modern VSC systems like `Github` or `Gitlab` (and others) allow us to also seamlessly deploy, test and do other important things with our codebase.

### Setting up `git` 🧰 

Open git bash if you are using windows or any terminal on other OS:

#### Setup your name:

`git config --global user.name "name surname"`

#### Setup email:

`git config --global user.email full@email.com`

#### Check settings:

`git config --list`


### Creating an empty project? 📃 
Open [www.github.com](http://www.github.com/). Login and hit `Start a project`. Give it a name and click `create repository`.

## How to start working with git?

### First scenario (other we will find out next week)

What if you already had a codebase and now suddenly you want to start tracking it? Not a problem.

Initiate git project in the directory of your choice:

`git init`

Now you can check git status once again:

`git status`

To start tracking all files simply:
```
git add . 
git commit -m "initial commit"
git remote add origin https://github.cds.internal.unity3d.com/mantassk/Test.git
```

And just like that you now have a `repository` that is being tracked.

Now we have to 'push' it to remote:

`git push origin <your_branch_name>` 
