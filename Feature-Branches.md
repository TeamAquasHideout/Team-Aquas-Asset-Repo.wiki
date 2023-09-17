# PCG Feel free to mess with literally the entire layout if you want :)

# What's the Feature Branch wiki?
First, if you want to skip to the Feature Branches, [click here!](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#feature-branch-quick-lookup)

Description


# How is it organized?
The Feature Branches are organized by developers.


# How do I pull a feature branch?
You use git remote and pull command to pull in a feature branch.

That is,
`git remote add Pawkkie https://github.com/Pawkkie/pokeemerald-expansion`

Here, you can replace `Pawkkie` and his GitHub link with other feature branch developers', but you can't use the same remote name for another repo.

`git pull Pawkkie start-menu-clock`

Here, you can replace `start-menu-clock` (and `Pawkkie`) with the branch (and remote) you want, from any GitHub, but they should be added as a remote.


# Feature Branch Quick Lookup
- Pawkkie
  * [Start Menu Clock](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#start-menu-clock)
  * [Ability Changer](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#ability-changer)
  * [Town Map](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#town-map)

- PCG
  * [New Evolution Methods](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#new-evolution-methods)


## Pawkkie
GitHub Repo: https://github.com/Pawkkie/pokeemerald-expansion

### [Start Menu Clock](https://github.com/Pawkkie/pokeemerald-expansion/tree/start-menu-clock)
Adds a clock that tracks the in-game time to the start menu, as seen below. See the branch for details.

![start_menu_clock](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/61a7e694-7891-4da6-89c3-7727d18eea6f)


### [Ability Changer](https://github.com/Pawkkie/pokeemerald-expansion/tree/ability-changer)
Adds a new Abili-Change item that acts as an Ability Capsule and an Ability Patch in one, letting the player select either ability. Handles 1 and 2 ability mons appropriately.

https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/b6a53e0a-c06b-4f39-9e3c-6b14706f47b0

### [Town Map](https://github.com/Pawkkie/pokeemerald-expansion/tree/town-map)
Adds a Town Map implementation that's really just hijacking the Fly Map without letting you fly or printing the text. This is NOT a fully ported FRLG Town Map, I'm just using this implementation and was asked for it.

https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/b14d6f87-919a-493c-b5a0-63a469b82ce6

## PCG
Github Repo: https://github.com/PCG06/pokeemerald

### [New Evolution Methods](https://github.com/PCG06/pokeemerald/tree/evolutions)
Adds additional evolution methods for regional variants, move specific gender evolution for Basculegion (doesn't take recoil into effect).
See gif below

![joop1](https://raw.githubusercontent.com/PCG06/PCG06/asset/evolutions.gif)



