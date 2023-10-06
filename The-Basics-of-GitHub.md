# Setting Up GitHub
Before you start, you'll need to do a few things if you haven't already:
- [Make a GitHub account](https://github.com/signup)
- [Download GitHub Desktop](https://desktop.github.com) and sign in to your account
    - You don't _need_ GitHub Desktop and can use terminal commands instead, but if you're in a position where you're reading this tutorial, I cannot recommend it enough and will assume you'll be using it.

# Starting a New Project
## Making A Fork
Now that you have a GitHub account, navigate to the repository you would like to base your work on. If you're on this tutorial page, that's likely either [pokeemerald](https://github.com/pret/pokeemerald) or [pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion). Once there, click the "Fork" button in the top right. Fill in a repo name and description, and then click "Create Fork". This example image is making one for Pokefirered as I already have a pokeemerald-expansion fork and can't make a new one it, but the steps are the same. Once the loading bar is finished, you'll have a fork!

![image](https://github.com/Pawkkie/pokeemerald-expansion/assets/61265402/60d8619d-94e7-4c60-a918-385be57c7bac)

## What's A Fork?
A fork is your personal copy of this repository. You're in control of it and can change whatever you want about it without affecting the repository you forked. A fork is a new repository that shares code (and also visibility settings, though this likely doesn't matter to you) with the original repository, known as the "upstream" repository. Forking a repository means that your fork stays connected with the upstream repository; think of it like you're establishing a new town (your fork) down the river from a major city (the upstream repo). Much like the original repo is referred to as the "upstream" repo, your repo is referred to as "downstream" from the original repo. You may see contributors to pokeemerald-expansion or any of these other repos talking about how a change "will affect downstream users" or something similar, and that means they're thinking about you!

Much like the town and the city being connected by a river, your fork and the upstream repo are also connected. You'll get a message at the top of your repo that keeps you updated with how many commits ahead of the base repo you are (these are changes you're adding that aren't in the base repo), and also how many commits behind you are (these are changes to the base repo that you haven't added yet). Having a "commits behind" message generally means it's time to update your repo with the upstream changes if you'd like to stay up to date. See [Updating Your Fork]() for how to do that.

The commit message will look something like this:

![CommitsAhead](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/b4c64bc5-3583-4811-9e96-d2b3444f7871)

The main benefits of forking for our purposes are that it's very easy to update with new contributions the repository receives, and it's very easy to submit your own contributions to the upstream repository. Updating will be a very manual process otherwise, and contributing to the upstream repository will be impossible if you decide to later on.

## Getting Your Fork On Your Machine
Now that you've got your own copy of the repository hosted on your GitHub, you'll want a copy on your machine so you can make changes to it and build your game. A very important concept that most new GitHub users struggle with is that *your local copy is just a copy, and the remote copy hosted on GitHub is the master copy*. It doesn't matter if you delete your entire file structure on your local machine, your project is still safe on GitHub. You can get your repository set up on 7 different computers, and the master copy is still safe on GitHub. Your local copy is just a means of *accessing* your repo to do things with it. A list of common commands that let you interact with the remote copy of your repo will be explained in [Basic Features Overview](), though though the most important ones will be covered in [Making Changes To Your Repo: Commit, Push, and Pull]().

To get a copy of your remote repo hosted on GitHub onto your machine, called "cloning", open up GitHub Desktop and click on the "Add" button underneath Current Repository at the top right. Choose "Clone an existing repository," then choose the fork you just made from the options menu. Specify a local path to whatever folder you'd like to build the repository in, and then click "Clone." Once it's finished, you'll have a local copy of the fork you just made in that location. 

## Making Changes To Your Repo: Commit, Push, and Pull
The three most basic and important ways that the local and remote copies of your repo interact with one another are through these commands. 

### Commits
Making a "commit" essentially marks a checkpoint in your work; any changes you've made since the last commit (or from the upstream repository if this is your first commit) will be grouped together as a "commit". Git is primarily about *version management*, and commits are the foundation on which that versioning is built.

Say you make a change to your repo every day for six months, and you find a bug on month 6 that's occurring somewhere you don't think you've touched for two months. How do you find the cause? With git, it's as simple as checking through your history of commits to figure out which commit introduced the bug, and then fixing whatever the issue turns out to be there. It doesn't necessarily make fixing the bugs easier, but it makes figuring out what introduced them MUCH easier. This uses a different command called `git checkout` that I'll cover in [Overview of Useful Git Commands]().

For now, the key takeaway is that making commits is super important. Make them more often than you think you need to when starting out. A good rule of thumb is that every complete feature change should get a commit, as should anything that you've confirmed is working. Add a new overworld sprite successfully? New commit. New Pokemon? New commit. New item? New AI behaviour? New feature? All commits.

I've made new commits just to update comments before. Having too many is not really an issue. Having too *few* certainly can be.

To make a new commit, open up GitHub Desktop. I generally just leave GitHub Desktop open all the time while I'm working on my project. If you've made any changes since the last commit, they'll be displayed for you. Here's an example.

![NewCommit](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/c80b1d3e-0574-4259-b1e4-8cf0edc0a8ad)

The left panel shows all changed files, the right panel shows all changes in the currently selected file, and the bottom left has boxes where you enter the summary (what label the commit will have on GitHub) and description (any extra notes you might need, though entirely optional).

If you want to discard all of your changes, you can right click on the "X changed files" message and then "Discard all changes". If you want to discard your changes to a particular file, you can right click that file in the changed files list and only discard its changes instead.

If you're happy with your commit, then click the blue "Commit to <branch>" button in the bottom left. You'll only have one branch by default, which will be the name listed. Using multiple branches will be covered in the [Branches]() section.

### Pushing
In short, pushing is how you move new commits from the local copy of your repository to the remote copy of your repository. Generally, your workflow with git will involve making a commit for the new changes you've done once you're happy with them, and then immediately pushing them to the remote repository hosted on GitHub. Remember, the remote repo hosted on GitHub is the *master copy*, your local one is just a clone. If you don't move commits from your local copy to the remote copy, your project won't have the new changes you've made.

If at any time you have local commits that have yet to be pushed to your remote repository, such as after making a new commit or performing a merge, GitHub Desktop will prompt you to Push those channels with a blue button on the right panel. If you've got more than one commit waiting to be pushed, GItHub Desktop will also tell you how many commits you'll be pushing. While working on your own this will likely be one at a time in most cases, though after merging feature branches or upstream updates you can push several at a time. Nothing to worry about.

### Pulling
While pushing moves new commits from your local copy to your remote copy, pulling moves commits from the remote copy to your local copy. The "Fetch origin" button in the top right of GitHub Desktop will change to prompt you if there are new changes in the remote repo that aren't in your local copy that you might want to grab, and clicking that button will pull them for you. This most often happens in cases where you're working on multiple branches, or where you're working on multiple machines.

Let's say you have two computers, 1 and 2, and a new commit. You make the commit on computer 1 while you're at work, push it to the remote, and shut off the computer to go home. Once at home, you fire up computer 2 and want to continue working on the project. You'll first have to pull that new commit you made at work from the remote repo to your local repo, using the button in the top right. Nothing too scary.

Merging is also technically pulling, though I'll cover merging in dedicated sections for [Updating Your Fork](), [Merging Feature Branches](), and [Merge Conflicts]().

# Updating Your Fork
This repository is unusual when compared to the decomps in the sense that if you don't delete anything, you should never have merge conflicts. This'll make updating super easy. Click on the "Sync fork" button in the top right on GitHub to update your fork from there with anything that's changed with the main repository, or run `git merge upstream/main` from your terminal, whichever you prefer. If for whatever reason there are any conflicts, you'll have to run `git merge upstream/main` from the terminal instead.

If you run "Sync fork", you'll have to click the "Fetch origin" button in GitHub Desktop so you can move the updates from your fork that's hosted on GitHub to your local copy. If you instead run the merge from the terminal, you'll have to `commit` those changes in GitHub Desktop, which I'll cover in the next section.

# Merging Feature Branches

# Merge Conflicts

# Branches

# Overview of Useful Git Commands

