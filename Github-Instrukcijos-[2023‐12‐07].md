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

I created a project named "Test4".  Also, there are some useful tips and commands that you can use later like "git remote add origin https://github.com/MantsSk/Test4.git" (change to your repository name)

<img width="1576" alt="image" src="https://github.com/MantsSk/CA_PTUA10/assets/22573801/a37cd016-d7b8-41ad-9304-e3e3eecc165c">

We will follow our own instructions at the bottom

## How to start working with git?

### First scenario (other we will find out next week)

What if you already have a local codebase and now suddenly you want to start tracking it? Not a problem.

Initiate git project in the directory of your choice. For example I have some python files ready to be tracked, I go to terminal, to that folder and type: 

`git init`

Now you can check git status once again:

`git status`

Now you can check what git branch are you on. 

`git branch`

Mine is **main**

To start tracking all files simply:
```
git add . 
git commit -m "initial commit"
git remote add origin https://github.com/MantsSk/Test4.git
```

And just like that you now have a `repository` that is being tracked.

Now we have to 'push' it to remote github website:

`git push origin <your_branch_name>` 

### Full commands example:
```
(venv) mantasskara@mantasskara-9T5M Pairwise % git init
Initialized empty Git repository in /Users/mantasskara/PycharmProjects/Pairwise/.git/
(venv) mantasskara@mantasskara-9T5M Pairwise % git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .idea/
        main.py

nothing added to commit but untracked files present (use "git add" to track)
(venv) mantasskara@mantasskara-9T5M Pairwise % git add .
(venv) mantasskara@mantasskara-9T5M Pairwise % git commit -m "first commit"
[main (root-commit) 9a5c773] first commit
 7 files changed, 38 insertions(+)
 create mode 100644 .idea/.gitignore
 create mode 100644 .idea/Pairwise.iml
 create mode 100644 .idea/inspectionProfiles/profiles_settings.xml
 create mode 100644 .idea/misc.xml
 create mode 100644 .idea/modules.xml
 create mode 100644 .idea/vcs.xml
 create mode 100644 main.py
(venv) mantasskara@mantasskara-9T5M Pairwise % git remote add origin https://github.com/MantsSk/Test4.git

(venv) mantasskara@mantasskara-9T5M Pairwise % git push origin main
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 10 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (11/11), 1.39 KiB | 1.39 MiB/s, done.
Total 11 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/MantsSk/Test4.git
 * [new branch]      main -> main
(venv) mantasskara@mantasskara-9T5M Pairwise % 
```