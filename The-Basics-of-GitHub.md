# Setting Up The Repository
You've got two options when it comes to setting up a copy of the repository, making an isolated local copy on your machine and making a fork of it on GitHub. I'll cover them separately.

If you're already familiar with GitHub, I'd very strongly recommend just forking the repository. If you're not, I'd still recommend that, and a tutorial for how to do so will follow shortly.

## Isolated Local Copy
Pros:
- Fast setup

Cons:
- No updates, have to download new material manually
- More difficult to submit assets, have to go through Discord

Install:
Click on the big green "Code" button, then "Download ZIP". This'll just give you a folder with all of the repo's contents.

## Fork
Pros:
- Nearly automatic updates
- Very easy to submit assets

Cons:
- Slower initial setup if you're unfamiliar with GitHub

Install:
Click on the "Fork" button, then follow the prompts. If you're new to GitHub, please read the next section. 


# How do I set up GitHub? What's a fork and how do I make one?
Before you start, you'll need to do a few things if you haven't already:
- [Make a GitHub account](https://github.com/signup)
- [Download GitHub Desktop](https://desktop.github.com) and sign in to your account
    - You don't _need_ GitHub Desktop and can use terminal commands instead, but if you're in a position where you're reading this tutorial, I cannot recommend it enough and will assume you'll be using it.

## Making A Fork
Now that you have a GitHub account, navigate to this repository's [main page](https://github.com/Pawkkie/pokeemerald-expansion) and click the "Fork" button in the top right. Fill in a repo name and description, and then click "Create Fork". This example image is making one for Pokefirered as I already own this repo so can't fork it, but the steps are the same. Once the loading bar is finished, you'll have a fork!

![image](https://github.com/Pawkkie/pokeemerald-expansion/assets/61265402/60d8619d-94e7-4c60-a918-385be57c7bac)

# Getting Your Fork On Your Machine
Now that you've got your own copy of the repository hosted on your GitHub, you'll want a copy on your machine so you can grab files from it whenever you like. Open up GitHub Desktop and click on the "Add" button underneath Current Repository at the top right. Choose "Clone an existing repository," then choose the fork you just made from the options menu. Specify a local path to whatever folder you'd like to build the repository in, and then click "Clone." Once it's finished, you'll have a local copy of the fork you just made.

# What's A Fork And Why Is It Useful?
A fork is your personal copy of this repository. You're in control of it and can change whatever you want about it without affecting this repository. In this case, a fork is useful in two main ways: it's very easy to update with new contributions the repository receives, and it's very easy to submit your own contributions to the main repository.

## Updating Your Fork
This repository is unusual when compared to the decomps in the sense that if you don't delete anything, you should never have merge conflicts. This'll make updating super easy. Click on the "Sync fork" button in the top right on GitHub to update your fork from there with anything that's changed with the main repository, or run `git merge upstream/main` from your terminal, whichever you prefer. If for whatever reason there are any conflicts, you'll have to run `git merge upstream/main` from the terminal instead.

If you run "Sync fork", you'll have to click the "Fetch origin" button in GitHub Desktop so you can move the updates from your fork that's hosted on GitHub to your local copy. If you instead run the merge from the terminal, you'll have to `commit` those changes in GitHub Desktop, which I'll cover in the next section.