# Little experience with Github guide. 

## Setting up Git on Windows/MAC 

This atlassian tutorial is a greate place to start. 

https://www.atlassian.com/git/tutorials/install-git

## Clone the repo

Using the CMD provided by git bash or the Mac terminal. 

```bash
mkdir Projects
cd Projects
git clone https://github.com/serialbandicoot/metallize.git
# if using ssh git clone git@github.com:serialbandicoot/metallize.git
```

## Creating a new branch

In order to contribute a branch off develop is recommended. 

From the root directory e.g. metallize

```bash
git checkout -b feature-branch-name
```

if your using an IDE, like RubyMine open the project and look out for the switched brach. 

## Making changes and commiting

After making a change for example to an existing file/s you can check the change before pushing. 

```bash
git status
git add .
git commit -m "These are my changes I hope you like them"
git push
```

`git status`
This will show changes you’ve made on the current branch 

`git add .`
This will stage all files show in the `git status` report. 

`git commit -m "comments"`
This will add the changes to your local feature branch 

`git push`
This will push the changes locally to a remote branch. You may get a message telling the branch does not exist and to copy and try again. Do this!

## Making more changes 

Whilst the branch is still available you can repeat the above steps. 

## Creating a Pull Request (PR)

GitHub should now be aware of your branch. You can check on the main library homepage. 

Select Create Pull Request choosing your feature branch and master. 

## Review

The owner of the library will review the changes and more than likely tell you how to do it
differently. Sadly they have the keys, persevere!

If you need to make changes, follow the procedure outlined above. 

Once key holder is happy you can merge. 

## Merge conflict.

It just happens! Before you attempt to merge it’s worth pulling in any changes from the master branch into your local one. This will allow you to firstly keep up with master and second to minimise merge conflicts. 

To pull in changes from master, there are severel options. 

1.
`git pull master`

2.
```bash
git checkout master
git pull master
git checkout feature-branch 
git merge master
```

3.
```bash
git merge origin/master
```

With the second option if you switch branch and you have made changes then you will need to stash them or commit them first. 

## Stashing 

If you have some changes, however you want to quickly switch branch without going through a commit. You can stash. 

```bash
git stash
```

You can now switch branch without errors or warnings. 

However you’ve now got stashed changes. 

If for example you want to apply the changes you have stashed to another branch. Switch into it with `git checkout branch-name` then. 

```bash
git stash pop
```

## Resolving Merge conflicts 

Git helpfully will highlight all areas which it cannot automatically merge. If you open the file in a text editor. You will see <<< GIT STUFF. 

Use an editor, which helps resolve merge conflicts. Doing this manually will bring pain. 

Sometime a window will pop up with the details of
The merge. Select the following. 

```bash
ESC key
:
q!
```