# The Basics of Git and GitHub
_Pawkkie and RavePossum_

## Table of Contents
- [What are Git and GitHub?](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#What-are-Git-and-GitHub)
- [Setting up Git](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Setting-up-Git)
- [Setting Up GitHub and GitHub Desktop](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Setting-Up-GitHub-and-GitHub-Desktop)
- [Starting A New Project](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Starting-A-New-Project)
- [Making Changes To Your Repo: Commit, Push, and Pull](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Making-Changes-To-Your-Repo-Commit-Push-and-Pull)
- [Using An Existing Project](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Using-An-Existing-Project)
- [Updating Your Fork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Updating-Your-Fork)
- [Merging Feature Branches](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Merging-Feature-Branches)
- [Branches](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Branches)
- [Overview of Useful Git Commands](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Overview-of-Useful-Git-Commands)
- [Common Terms](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Common-Terms)
- [Common Errors](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Common-Errors)

# What are Git and Github?

- **Git** is a version control software - it tracks the state of all the files in your project at any given time. In Git terms, your project will be referred to as a repository (or repo). Git allows you to save snapshots in time of all your files, which lets you rewind to older ones or search through them with ease. Everything is tracked through sets of changes called commits. It's like backing up your project but on steroids.

    Git is notable for its branch feature, which makes it easy to flip flop around to different versions of your code and try new things without worrying about messing up. It also allows you to merge other peoples' code and collaborate easily.

    By itself, Git only has a command line (text-based) interface, but you can download programs that allow you to use a graphical interface (like GitHub Desktop below).

- **GitHub**, on the other hand, is simply a website for hosting Git repositories. 

- **GitHub Desktop** is a visual program for working with Git offered by GitHub. This guide focuses on using GitHub Desktop, but most of it should be applicable to any method of working with Git.

# Setting up Git

This part is easy. If you're using WSL or Linux for your decomp project, most distros will already come with git preinstalled. 

<details>
<summary><i>What if for some reason I don't have Git or it can't find it?</i></summary>

>   For Debian or Ubuntu: <code>sudo apt install git-all</code><br>
>   For MacOS: install XCode<br>
>   For Windows (NOT WSL): Download the installer <a href='https://git-scm.com/download/win'>on the Git website here</a>.<br>
I want to reiterate that this is very uncommon and you probably don't need to do this.
</details>


# Setting Up GitHub and GitHub Desktop

Before you start, you'll need to do a few things if you haven't already:
- [Make a GitHub account](https://github.com/signup)
- [Download GitHub Desktop](https://desktop.github.com) and sign in to your account
    - You don't _need_ GitHub Desktop and can use terminal commands instead, but if you're in a position where you're reading this tutorial, I cannot recommend it enough and will assume you'll be using it.

Note that **GitHub Desktop is very slow if you're using WSL2**, and while the contents of this guide will still apply, the pragmatics are written for desktop. You'll likely want to use either just the command line, VSCode's source control, or another alternative tool.

If you'd like to exclusively use the command line, or just want an alternative tutorial, I'd recommend [Lunos's guide](https://www.pokecommunity.com/showthread.php?t=432321).

# Starting A New Project
This is the section for if you're starting a new project totally from scratch. If you've decided to use git after already getting a project set up and potentially having already made changes to it, start with [Using An Existing Project](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#using-an-existing-project) instead.

Note also that once you're done making a fork, you'll have to go through the steps in the `INSTALL.md` of whatever repository you forked to finish getting it set up and ready to compile.

## Making A Fork
Now that you have a GitHub account, navigate to the repository you would like to base your work on. If you're on this tutorial page, that's likely either [pokeemerald](https://github.com/pret/pokeemerald) or [pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion). Once there, click the "Fork" button in the top right. Fill in a repo name and description, and then click "Create Fork". This example image is making one for Pokefirered as I already have a pokeemerald-expansion fork and can't make a new one it, but the steps are the same. Once the loading bar is finished, you'll have a fork!

![image](https://github.com/TeamAquasHideout/pokeemerald-expansion/assets/61265402/60d8619d-94e7-4c60-a918-385be57c7bac)

## What's A Fork?
A fork is your personal copy of this repository. You're in control of it and can change whatever you want about it without affecting the repository you forked. A fork is a new repository that shares code (and also visibility settings, though this likely doesn't matter to you) with the original repository, known as the "upstream" repository. Forking a repository means that your fork stays connected with the upstream repository; think of it like you're establishing a new town (your fork) down the river from a major city (the upstream repo). Much like the original repo is referred to as the "upstream" repo, your repo is referred to as "downstream" from the original repo. You may see contributors to pokeemerald-expansion or any of these other repos talking about how a change "will affect downstream users" or something similar, and that means they're thinking about you!

Much like the town and the city being connected by a river, your fork and the upstream repo are also connected. You'll get a message at the top of your repo that keeps you updated with how many commits ahead of the base repo you are (these are changes you're adding that aren't in the base repo), and also how many commits behind you are (these are changes to the base repo that you haven't added yet). Having a "commits behind" message generally means it's time to update your repo with the upstream changes if you'd like to stay up to date. See [Updating Your Fork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#updating-your-fork) for how to do that.

The commit message will look something like this:

![CommitsAhead](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/b4c64bc5-3583-4811-9e96-d2b3444f7871)

The main benefits of forking for our purposes are that it's very easy to update with new contributions the repository receives, and it's very easy to submit your own contributions to the upstream repository. Contributing to the upstream repository through pull requests is only possible from a fork.

For instructions to create a cloned repo on GitHub that isn't a fork, see the [Can't Fork common error](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#cant-fork--no-available-destinations-to-fork).

## Getting Your Fork On Your Machine
Now that you've got your own copy of the repository hosted on your GitHub, you'll want a copy on your machine so you can make changes to it and build your game. A very important concept that most new GitHub users struggle with is that *your local copy is just a copy, and the remote copy hosted on GitHub is the master copy*. It doesn't matter if you delete your entire file structure on your local machine, your project is still safe on GitHub. You can get your repository set up on 7 different computers, and the master copy is still safe on GitHub. Your local copy is just a means of *accessing* your repo to do things with it. The most common commands that let you interact with the remote copy of your repo will be covered in [Making Changes To Your Repo: Commit, Push, and Pull](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#making-changes-to-your-repo-commit-push-and-pull), though some others are listed in [Overview of Useful Git Commands](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#overview-of-useful-git-commands).

To get a copy of your remote repo hosted on GitHub onto your machine, called "cloning", open up GitHub Desktop and click on the "Add" button underneath Current Repository at the top right. Choose "Clone an existing repository," then choose the fork you just made from the options menu. Specify a local path to whatever folder you'd like to build the repository in, and then click "Clone." Once it's finished, you'll have a local copy of the fork you just made in that location. 

## Making Changes To Your Repo: Commit, Push, and Pull
The three most basic and important ways that the local and remote copies of your repo interact with one another are through these commands. 

### Commits
Making a "commit" essentially marks a checkpoint in your work; any changes you've made since the last commit (or from the upstream repository if this is your first commit) will be grouped together as a "commit". Git is primarily about *version management*, and commits are the foundation on which that versioning is built.

Say you make a change to your repo every day for six months, and you find a bug on month 6 that's occurring somewhere you don't think you've touched for two months. How do you find the cause? With git, it's as simple as checking through your history of commits to figure out which commit introduced the bug, and then fixing whatever the issue turns out to be there. It doesn't necessarily make fixing the bugs easier, but it makes figuring out what introduced them MUCH easier. This uses a different command called `git checkout` that I'll cover in [Overview of Useful Git Commands](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#overview-of-useful-git-commands).

For now, the key takeaway is that making commits is super important. Make them more often than you think you need to when starting out. A good rule of thumb is that every complete feature change should get a commit, as should anything that you've confirmed is working. Add a new overworld sprite successfully? New commit. New Pokemon? New commit. New item? New AI behaviour? New feature? All commits.

I've made new commits just to update comments before. Having too many is not really an issue. Having too *few* certainly can be.

To make a new commit, open up GitHub Desktop. I generally just leave GitHub Desktop open all the time while I'm working on my project. If you've made any changes since the last commit, they'll be displayed for you. Here's an example.

![NewCommit](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/c80b1d3e-0574-4259-b1e4-8cf0edc0a8ad)

The left panel shows all changed files, the right panel shows all changes in the currently selected file, and the bottom left has boxes where you enter the summary (what label the commit will have on GitHub) and description (any extra notes you might need, though entirely optional).

If you want to discard all of your changes, you can right click on the "X changed files" message and then "Discard all changes". If you want to discard your changes to a particular file, you can right click that file in the changed files list and only discard its changes instead.

If you're happy with your commit, then click the blue "Commit to <branch>" button in the bottom left. You'll only have one branch by default, which will be the name listed. Using multiple branches will be covered in the [Branches](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#branches) section.

If you decide you actually don't want your commit to get pushed to your remote repo after you've already made it (this happens most commonly after finishing resolving merge conflicts and finding you still broke your codebase), no need to worry! You can go into the History tab, right click the offending commit, and select "Undo commit". 

![UndoCommit](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/dba99356-b941-49b2-bc86-60b0eaadc338)

You can only do this before pushing, as after pushing you'll have to either revert the commit (make a new commit undoing the prior commit) or reset to a particular commit (obliterate any history past a certain point you'd like to restart from), which will be covered in the [Overview of Useful Git Commands](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#overview-of-useful-git-commands) section.

### Pushing
In short, pushing is how you move new commits from the local copy of your repository to the remote copy of your repository. Generally, your workflow with git will involve making a commit for the new changes you've done once you're happy with them, and then immediately pushing them to the remote repository hosted on GitHub. Remember, the remote repo hosted on GitHub is the *master copy*, your local one is just a clone. If you don't move commits from your local copy to the remote copy, your project won't have the new changes you've made.

If at any time you have local commits that have yet to be pushed to your remote repository, such as after making a new commit or performing a merge, GitHub Desktop will prompt you to Push those channels with a blue button on the right panel. If you've got more than one commit waiting to be pushed, GItHub Desktop will also tell you how many commits you'll be pushing. While working on your own this will likely be one at a time in most cases, though after merging feature branches or upstream updates you can push several at a time. Nothing to worry about.

### Pulling
While pushing moves new commits from your local copy to your remote copy, pulling moves commits from the remote copy to your local copy. The "Fetch origin" button in the top right of GitHub Desktop will change to prompt you if there are new changes in the remote repo that aren't in your local copy that you might want to grab, and clicking that button will pull them for you. This most often happens in cases where you're working on multiple branches, or where you're working on multiple machines.

Let's say you have two computers, 1 and 2, and a new commit. You make the commit on computer 1 while you're at work, push it to the remote, and shut off the computer to go home. Once at home, you fire up computer 2 and want to continue working on the project. You'll first have to pull that new commit you made at work from the remote repo to your local repo, using the button in the top right. Nothing too scary.

Merging is also technically pulling, though I'll cover merging in dedicated sections for [Updating Your Fork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#updating-your-fork), [Merging Feature Branches](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#merging-feature-branches), and [Merge Conflicts](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#merging-feature-branches).

# Using An Existing Project
Once you're finished this section, you can go back and read [What's A Fork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#whats-a-fork) and [Making Changes To Your Repo: Commit, Push, and Pull](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#making-changes-to-your-repo-commit-push-and-pull) for details on how to use GitHub, and then continue reading from here. This section is only to cover the steps that are different between creating a new fork from an existing repo, and adding your already created project that is not a GitHub repo to GitHub.

If you followed the instructions in whatever decomp you using's `INSTALL.md` file, which you should have if you've gotten this far, then in doing so you'll have been instructed to `git clone` the repository onto your machine, even if you didn't realize it at the time. This is great because you've effectively already got a copy of the repository on your computer ready to go. You just need to tell GitHub that you want to treat that as its own repository that you own, as a fork of the decomp repository. This is much simpler than it might sound.

Open up GitHub Desktop and click on the Current repository dropdown on the top left, which might be blank if you haven't made any repositories yet. Then click the Add dropdown, and select "Add existing repository."

![AddingRepo](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/adaaec95-18b7-4110-b3e1-976e11fa5184)

Then you'll need to provide it the filepath to your folder. The easiest way to do this is just click Choose, navigate to where the project folder you'd like to add as a repository is, select it, and click "Select Folder". I'll be adding a base pokeemerald repository in this example, as I've already got pokeemerald-expansion setup.

![SelectFolder](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/0c607c90-a81b-495e-94ff-2f6e307f991c)

Once you've provided the filepath, click "Add repository". GitHub Desktop will likely need to think for a while while it adds everything, but because this folder is already a cloned version of the original repository, it'll sort it out without issue. Once it's finished you'll get a list of all the file changes, which will be all of them as this is the first time GitHub is seeing your copy of this repository, and a prompt at the bottom left that says you don't have access and suggests you make a fork. This is good! We want a fork. Go read [What's A Fork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#whats-a-fork) if you don't believe me.

![CreateAFork](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/59fbd82c-a24b-49f3-94ec-d56d42d3f8bb)

Click "Create a fork", and in the following dialogue select "Fork this repository". Then select "For my own purposes" in the "How are you planning to use this fork" dialogue, and click continue. That's it, you're done! You'll then need to commit all of the changes you've made before using Git all at once. You can read how to make a commit in the [Making Changes To Your Repo: Commit, Push, and Pull](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#making-changes-to-your-repo-commit-push-and-pull) section.

# Updating Your Fork
As mentioned earlier, updating your fork with upstream changes is a lot more automatic with git than without. You'll still run into [Merge Conflicts](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#merging-feature-branches) at some point, so feel free to read that section too. 

If GitHub has detected that your fork is out of date and shows you as being some number of commits behind, that means you might want to update your fork. If GitHub knows you can do this update without any conflicts, it's got ways to automate it for you. You can click on the "Sync fork" button in the top right of your repo's main page on GitHub itself to update your fork from there with anything that's changed with the main repository.

Alternatively, or if the "Sync fork" option is greyed out as there will be merge conflicts, you can run `git merge upstream/<BranchName>` from your terminal, where BranchName is whatever branch you're using to update with. For pokeemerald-expansion, for example, you'd run either `git merge upstream/master` or `git merge upstream/upcoming` depending on if you want the stable release branch or the development branch. If you're reading this wiki, you almost definitely want to at least start out with the `master` branch. Updating from the terminal will be by far the most common way of doing so. If there are merge conflicts, git will helpfully print out where they occur in the terminal for you to deal with. See the [Merge Conflicts]() section for details.

# Merging Feature Branches
When you find a feature branch either on our [Feature Branch Wiki](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Feature-Branches) or on pret's [Tutorials and Simple Modifications Wiki](https://github.com/pret/pokeemerald/wiki/Tutorials) or somewhere else altogether that you'd like to use, you've got two general approaches.

The first is copying over all of the changes listed in that feature branch's commit history manually into the appropriate files, and committing them to your repo yourself. This is useful for very small branches or potentially branches that have a lot of conflicts as you'll be manually resolving them by pasting in the code you want to keep and deleting whatever sections you don't want, or branches that you want to make sure you understand what the code is doing or where it's going better. If you do this method, make a commit once you're finished copying everything over and you've tested that it worked, and then push as you would normally.

The second is by using the pull command to have git merge it into your repository for you, and then resolving and potential conflicts that arise. This section will briefly go through how to do this, as the former approach is self explanatory.

First, you need to add a connection between your repo and the repo that hosts the feature branch you'd like to use, so git knows where to get everything. You do this using `git remote add <SomeLabel> <SomeURL>` If you want to pull my start menu clock branch for example, you'd run `git remote add Pawkkie https://github.com/TeamAquasHideout/pokeemerald-expansion`. I should note that `<SomeLabel>` can be whatever you'd like, it's just a label you can use to refer to that specific repo. Generally making labels match the author's name is a good idea, as authors frequently have several branches in the same repo and it saves you running this command every time or forgetting what label you've attached to a specific person.

Second, you need to pull the particular branch you want from that repository, using `git pull <SomeLabel> <BranchName>`. In the same example of my start menu clock branch, this would look like `git pull Pawkkie start-menu-clock`. The branch names are listed on the author's repo page in a dropdown list just below the repo title for you to reference.

If you want to add an additional feature branch from the same author, you don't need to run the first command again as you've already established a connection between your repo and theirs. For example if you also wanted my ability changer branch after merging the start menu clock, you could just run `git pull Pawkkie ability-changer` without having to do the `git remote add` again.

Note that once you've pulled the branch this way, you may have [Merge Conflicts](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub#merging-feature-branches) to solve. Once you've solved them (if there were any), you'll then need to push your changes to your remote repo as you would normally. GitHub Desktop will prompt you to accept the merge if there are no conflicts and warn you if there are, and once you accept them and make the commit you'll be good to go.

Note also that if you want to remove the connection for whatever reason, you can run `git remote rm <SomeUrl>` or `git remote rm <SomeLabel>`, both work. You can also rename the remote with `git remote rename <CurrentLabel> <NewLabel>`.

# Merge Conflicts
Merge conflicts are what happens when git can't automatically figure out how to put two codebases together. They're exceedingly common, and if you're pulling new feature branches or updating your repo with upstream changes you'll likely run into them at some point. There's no one-size-fits-all solution to resolving merge conflicts, and questions around resolving them are some of the most common fielded in any of the romhacking Discord servers.

This section will not cover actually solving the conflicts individually as they could be anything, but it *will* cover how to set yourself up to solve them yourself in brief.

Once you attempt to pull or merge something that generates conflicts, your terminal will tell you that they happened and what files they happened in. This is useful to give you a quick heads up for how extensive the conflicts might be, or at least how wide ranging. Here's a section of an especially bad case just for demonstration.

![Conflicts](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/2c87a255-2917-4651-883c-c941d2714ca7)

Each of the CONFLICT lines indicate a conflict in a particular file.

There's no need to panic in cases like this, all your work is safe. Your master copy is on the remote, remember? Nothing will happen to it until you push something, and you can't push anything if there are conflicts. The worst thing that happens is you have to cancel the merge, or you think you resolve the merge, commit it, build the game to test and learn that it actually broke something, and have to get rid of the commit before pushing it. Even if you do merge in dozens of bad changes and commit them by accident that are commands to bail you out, though this is less common. Check [Overview of Useful Git Commands] for details.

We'll look at how you can check what these conflicts are in a second, but first check out GitHub Desktop. It may take a second to load all the changes, and then it'll give you some popups.

![GitHub Desktop Merge Conflicts](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/5b33dd49-0126-4f77-9482-2ad9a807b6ff)

Much like what the terminal said, this is a list of files that have conflicts in them. Assuming you're using VSCode, you can open it up and click on the Version Control tab to go through the details. Note that if you decide to bail at this point, you can just click the "Abort merge" button in GitHub Desktop, and it'll get rid of everything for you.

![VSCode Version Control](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/2564de9e-a8b8-4226-bad6-751edd8804d3)

You can see a list of all the files that have conflicts, and then a list of all the files that have changes as a result of the merge but don't have conflicts. This screenshot is just a section of the list of conflicts. If you click on one of the listed files VSCode will take you there. You can also click the "Resolve in Merge Editor" button, which gives you a pane on the left of the incoming changes, a pane on the right of your current codebase, and a pane at the bottom showing your merged version, which is super useful. You can use the arrows in the top right to move up and down between individual conflicts. 

You'll then need to do the actual merge conflict resolution, which will vary enormously depending on what you're doing. Once you're done, you can tab back over to GitHub Desktop, which will tell you that all your conflicts have been resolved and you're ready to merge.

Before doing so, I'd recommend recompiling the game, as just because your merge conflicts are resolved doesn't mean the game will compile correctly. If it doesn't, fix the compiler's errors first, then go back to GitHub Desktop. It'll prompt you to accept the merge, which you do; then it'll list all of the changes you made to fix the compiler, which you'll have to commit (I usually use a summary message like "Fixing compiler errors for recent merge" or something) as well. Then push everything, and you're good to!

# Branches
From GitHub's documentation, "Branches allow you to develop features, fix bugs, or safely experiment with new ideas in a contained area of your repository. You always create a branch from an existing branch. Typically, you might create a new branch from the default branch of your repository."

Branches are especially useful if you want to work on something that will likely take several commits to put together completely without messing up your main project before it's finished. You can make a new branch, do the interim commits and development there, and then merge it into your main branch when you're finished.

Branches are also the way you can use Pull Requests to contribute to the upstream repository you're working off of if you like. You make a new branch in your repository that's based off of the appropriate branch of the upstream repository, add in your new feature, and then submit a pull request to that upstream repository using the new branch with the feature you're adding isolated.

If this sounds a bit advanced or over your head, don't worry about it. You never need to use branches, and if contributing is something you're interested in and you can't figure out how to set up a pull request properly, just ask in the appropriate community you're looking to contribute to.

This section will very briefly cover how you can make a branch and how you can merge changes from one branch into another.

## Making And Switching Between Branches
The middle dropdown at the top of GitHub Desktop is where you can switch between branches or make new ones. Your "currently checked out" branch is the branch that your local copy is currently using; if you switch between branches, your local repository will overwrite and change its contents to match the new branch.

![NewBranch](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/75feb8e3-599c-40d7-a85d-e48e25cc075f)

Remember, your local copy is not the master copy, the remote on GitHub is. Flipping between branches is totally safe, you can always go back to your main branch.

Whenever you make a new branch, the popup will indicate that you need to name it and that it'll be based on whatever your currently checked out branch is. If you want to make a branch to develop a feature, you should base it off of your project's main branch. 

If you want to make a branch to share a new feature you've got working, informally called a feature branch, you'll want to base it on whatever the main branch of your upstream repository is. For example, my project is based on pokeemerald-expansion, so I'll want to make a new branch based on pokeemerald-expansion's master branch. You'll then have to add whatever you new feature to this new clean branch, and you're done!

If you want to make a branch to contribute to the upstream repository in a pull request, you'll want to base it on the appropriate branch of that repository; for example, pull requests for pokeemerald-expansion only go to the master branch if they're bugfixes, otherwise they go to upcoming. Make sure your new branch is based on the appropriate one. Otherwise, this functions much like a feature branch, you're just then submitting that feature branch to the upstream repository in the form of a pull request.

## Merging Across Branches
Merging across branches is as simple as running `git merge <BranchName>`, where BranchName is the branch you'd like to merge into your currently checked out branch. For example, if I had a separate branch called new-feature to work on a new feature that's now finished, I would switch back to my main branch, and then enter `git merge new-feature` to merge the changes over. Then I'd push those changes, and I could delete the new-feature branch if I wanted to now that I'm done with it.

Note that for our purposes, if you're making changes to two branches in parallel, you want to be smart about merging like this. Say I have an isolated branch for my custom sprites called new-sprites, and my main release branch called release. I work on release almost all the time, and only do sprite changes in new-sprites, just to keep them isolated from all of my engine work.

In this case, you'd want to merge release into new-sprites every time you made changes to it, so new-sprites stays up to date. If you merge updates from upstream into release, for example, you don't need to resolve that merge again for new-sprites, you can just merge new-sprites with your release branch. Merging branches can go both ways.

# Overview of Useful Git Commands
This is not meant to be an exhaustive list of all git commands, nor is it meant to be holistic documentation of the ones presented. This is just meant to let you know that these commands exist, what they're used for, and provide an example of the command you can run. Reading further documentation if you're interested in more niche, detailed, or varied uses is strongly recommended.

Please read the [Making Changes To Your Repo: Commit, Push, and Pull](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub/#Making-Changes-To-Your-Repo-Commit-Push-and-Pull) section for details on those commands, as they're fundamental for using git at all.

Commit
* `git commit -a -m "<Commit Label>"`
* Adds and commits a change

Push
* `git push`
* Pushes commits from local repo to remote repo

Pull
* `git pull`
* Pulls commits from remote repo to local repo 

Checkout
* `git checkout <Branch>`
* Lets you check out Branch in your local repository. You can switch back to your working branch afterwards.
* This is extremely useful when trying to identify which commit introduced a bug. If you `git checkout <Commit#>`, your local repo will load exactly the state the repo was in at the time you made that commit. You can then recompile the game and test if the bug still exists; if it does, you need to go back to an older commit and check again. Doing this iteratively will eventually identify exactly the commit that introduced the issue, so you have a much narrower scope of where to look to try to fix it.

Cherry Pick
* `git cherry-pick <Commit#>`
* Lets you pull individual commits
* Has extensive alternate forms where you can specify a branch or a list of commits within a branch etc. Google around for more detailed documentation, it's out of scope for an introductory guide.
* `git cherry-pick -m1 <Commit#>` can be used to pull the merge commit of an entire PR. This is really useful if you're say, me (Pawkkie), with a project somewhere between 1.7.4 and 1.8.0 who needs to update through several very significant refactors, and you want to go PR by PR to make sure you can isolate the more complicated problems. You can scroll the Pull Requests of the parent repository, find the commit that merged it, and use this version of cherry pick to grab just that PR.

Revert
* `git revert <Commit#>`
* Adds a new commit undoing all of the changes in <Commit#>
* ⚠️**Note for merging: if you revert a merge, you will be unable to pull those changes from that branch again (it will not recognize that it needs to make any changes to your code). If you're planning on re-pulling the branch, you probably want to use `git reset` below instead.**
  <details>
  <summary><i>What if I've already reverted the merge commit?</i></summary>

  >   If you have already reverted and now you can no longer pull that branch, you can `git revert` your revert commit to restore the changes exactly as they were before, or you can `git reset` your repo to before the merge if you want to try to resolve the conflicts from the beginning again.
  </details>

Reset
* `git reset --hard <Commit#>`
* _Be careful with this one_
* Resets your project to the exact state it was at Commit#, and obliterates the history and existence of any commits in between. If you're working on a solo project, this is usually not a big concern, I've used this personally a few times especially starting out. This is a huge deal in collaborative projects, if you're working on the same repo as others and are all contributing and you're using this guide you need to do more research beyond this bullet point.
* Generally needs to be followed up with `git push -f origin <BranchName>`, which will generally also require you to enter your password 

Restore
* `git restore <filename>` for specific file
* `git restore .` for all files
* Restores specified file to what it was prior to any changes being made. Doesn't update your branch or make a new commit, just gets rid of changes to restore the file to the way it started. 

Bisect
* `git bisect <term>`
* Supports binary searching commits, really useful when trying to identify which commit caused a bug with a large number of commits to sort through
* Checks [docs](https://git-scm.com/docs/git-bisect) for details

Log
* `git log`
* Displays a list of all commits. You can use the arrow keys to navigate or press Q to exit the log.
* This has a number of flexible and useful arguments, like:
    * `git log --since="<time>"` - shows all commits since a certain time. You can enter things like "2 days" or a certain date.
    * `git log -n <#>` - shows the last # number of commits.
    * `git log -S <string>` - only shows commits that add or remove code that matches the string.
    * `git log --grep <string>` - only shows commits with a commit message that matches the string.
    * `git log -- <file path or directory path>` - only shows commits that altered the given file or a file in the given directory. Note that this **must** be passed in as your last argument.
    * `git log --oneline` - displays hash and the commit's subject line in a compact, scannable format, with one commit per line.
* Also note that all of the arguments above can be mixed and matched to your heart's content. For example, the following command:  
`git log --since="6 months" -n 3 -S Pokemon --grep Fixed -- src/`  
 will retrieve the last:
    * 3 commits 
    * Made in the past 6 months 
    * That changed a line of code with "Pokemon" in it
    * That had a commit message with "Fixed" in it
    * That changed a file in the `src/` directory. 
 

Pretty neat, huh?

# Common Terms
- git: The version control software used to track all changes to your project.
- Local git repo: The project and all the code you have stored on your machine.
- Remote repo: A different git repo that your local one gets connected to. Typically one stored online.
- GitHub: A website where you can store a git repository online. This allows you to backup your code and share it with other people, or to work on your project with multiple devices.
- GitHub Desktop: a program with a graphical interface for working with git.

# Common Errors
## Divergent Branches
**Error:**
The details of how and why this error works are beyond the scope of this guide, but it essentially requires you to change your merge settings.

![DivergentBranches](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/d8570752-7340-40a7-8a98-c625cd42e850)

**Fix:**
Run `git config --global pull.rebase false` to turn rebase merging off. This is a pretty common error when you're merging for the first time ever, and only needs to be run once. Once you've run this command, run the pull or merge command you ran previously again.


## HTTP 2.0
**Error:**
In the wise words of RavePossum, GitHub has a rough time when you use HTTP 2.0 for some reason.

![HTTPError](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/61265402/b805aaff-ac0c-4488-84a4-487a9180ebb5)

**Fix:**
You can force GitHub to use HTTP1.1 by running `git config --global http.version HTTP/1.1`, and then running whatever you ran previously again.

This can also be the result of an unstable internet connection. You can try a couple more times, or simply try again later.

If none of that works, try switching to using SSH as detailed in [Authentication for Command Line Git](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Authentication-for-Command-Line-Git).

## Support for password authentication removed

Having issues pushing code with command line git, like below? Check out [Authentication for Command Line Git](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/wiki/Authentication-for-Command-Line-Git).

```bash
remote: Support for password authentication was removed on August 13, 2021.
remote: Please see https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories#cloning-with-https-urls for information on currently recommended modes of authentication.
fatal: Authentication failed for ...
```

## GitHub Run Failure

![image](https://github.com/TeamAquasHideout/Team-Aquas-Asset-Repo/assets/145081120/61f0aac4-d547-4945-b0af-6acbf6e44d26)

If you get an email from GitHub saying something like `Run failed`, GitHub has automatically enabled CI for your repository. CI (continuous integration) is a form of testing used on bigger projects to ensure things don't break. For most hackers' purposes, this is totally unnecessary. 

You can turn it off by:
1. Going to your repository on GitHub
2. Selecting "Actions"
3. Selecting "CI"
4. Clicking the 3 dots at the top right
5. Selecting "Disable Workflow"

## Refusing to Merge Unrelated Histories

![image](https://github.com/user-attachments/assets/3d927aff-cd52-4200-bd43-25298ea725cc)

You cannot merge 2 git branches that do not have a shared history. If you're merging 2 branches that *should* have a shared history (e.g. merging a pokeemerald-based branch into your pokeemerald project), it's likely you've downloaded the repo as a zip file or some other method that does not copy the full history. If this is the case, and you would like to be able to pull branches, you'll need to re-clone the project using `git clone` and copy all of your existing changes over.

## Can't Fork / No Available Destinations to Fork

![image](https://github.com/user-attachments/assets/cdaf3870-dfe5-4a1f-86d4-ee996307fd1b)

You can only have one fork per "fork network" of related GitHub repositories. For example, since pokeemerald-expansion is (indirectly) forked from pokeemerald, you cannot have a fork of both. If you would like to have a copy of two repos in the same network on GitHub, you'll just need to clone and push the second repo to a blank GitHub repo. **The only difference between a fork and a cloned repo pushed to GitHub is that you can only create pull requests from forks**. Pull requests are for contributing to other projects so this may make no difference at all for you.

To clone and push to a blank GitHub repo, start by creating a new blank repo on the GitHub site, which you can do from the home page:

Make the Repo            |  Get the URL
:-------------------------:|:-------------------------:
![image](https://github.com/user-attachments/assets/dd0f9ad0-8e27-48a9-a1b0-4fca30983975)  |  ![image](https://github.com/user-attachments/assets/0e001e90-1d07-4664-8a2e-1685fb64ddd8)

Make sure to grab the URL it gives you for the new repo. I will refer to this below as `<blank repo URL>`, and I will use pokeemerald as an example. Then you would just need to run the following commands:

```bash
git clone https://github.com/pret/pokeemerald.git
cd pokeemerald
git remote rename origin upstream
git remote add origin <blank repo URL>
git push -u origin
```

Once it's done pushing, your clone should be all set up on GitHub.