# UI and Menu Resources
_redsquidz_


UI (user interface) and menus can be a pain in the butt, so I've collected some resources to aid in your learning endeavors! <!--As windows are a part of UI, I'll summarize the building of one at the highest, most general sense to help form a concept of the structure. Hopefully this will help guide your way through these resources.-->

These do require some familiarity with how the code runs (namely, Tasks and Callbacks), so if you're just starting out, Grunt_Lucas has you covered! He's gone through the trouble of collecting some resources, which I'll be linking in his section. Now, without further ado and at your perusal...

<!--UI is formed as follows. I'll indicate which parts are needed for windows with a little annotation.-->

[Debug Menu Tutorial](https://gist.github.com/ketsuban/1751fd9cdca331831fe4da9283675465) (by **Ketsuban**)

> Aside from providing the base for the extremely popular Debug Menu you'll more than likely see circulating through the decomp community, this is a wonderful example of how to create your first window and populate it with actions. The author, Ketsuban, even gives a detailed breakdown of what is happening in each section of the code to make it digestible. An excellent starting point!

[Sample-Ui](https://github.com/rh-hideout/pokeemerald-expansion/compare/master...grunt-lucas:pokeemerald-expansion:sample-ui) (by **grunt-lucas**)

> This is a heavily commented user interface that, in game, simply provides a template for a pokedex. However, it goes into inserting and animating sprites, transitioning between the overworld and the ui, reading and handling player input, and much much more! It's perfect for those looking to do a deep-dive and have a huge amount of relevant information presented in one place. The author, Grunt Lucas, has some suggested background reading material throughout which I'll link in the **Helpful Links!** drop down below for easy-clicking.

<details>
<summary>Helpful Links!</summary>

***

Declarations, Definitions, and the "extern" keyword:
* https://www.cprogramming.com/declare_vs_define.html

Callbacks and Tasks:
 * https://github.com/pret/pokeemerald/wiki/Overview%E2%88%B6-The-Game-Loop
 * https://github.com/pret/pokeemerald/wiki/Overview%E2%88%B6-The-Task-System

Tiles, tilemaps, charblocks, screenblocks:
 * https://www.coranac.com/tonc/text/objbg.htm
 * https://www.coranac.com/tonc/text/regbg.htm
 * https://ianfinlayson.net/class/cpsc305/notes/13-tiles <--- this is a highly recommended resource
* https://www.coranac.com/tonc/text/tte.htm#sec-chr

GBA graphics basics:
 * https://www.coranac.com/tonc/text/video.htm
 * https://ianfinlayson.net/class/cpsc305/notes/06-gba1

GBA Memory Layout:
 * https://www.coranac.com/tonc/text/hardware.htm#sec-memory
 * https://problemkaputt.de/gbatek.htm#gbamemorymap

DMA (Direct Memory Access):
 * https://www.coranac.com/tonc/text/dma.htm
 * https://ianfinlayson.net/class/cpsc305/notes/14-memory

General Resources:
 * TONC GBA tutorial: https://www.coranac.com/tonc/text/toc.htm
 * Computer systems course with focus on GBA: https://ianfinlayson.net/class/cpsc305/
 * GBATEK reference docs: https://problemkaputt.de/gbatek.htm
 * Copetti GBA Architecture: https://www.copetti.org/writings/consoles/game-boy-advance/

***
</details>

[UI Shell](https://www.pokecommunity.com/showpost.php?p=10441093) (by **ghoulslash**) and if PokeCommunity is giving you trouble, [alternative link here](https://github.com/pret/pokeemerald/compare/master...ghoulslash:pokeemerald:ui_shell)

> This was the basis for the Sample Ui above. If you're looking for a Ui template and prefer to find your way around, this is a great resource by ghoulslash. There's some helpful comments to nudge you in the right direction, but for the most part ghoulslash takes a step back and lets you learn things at your own pace.

[Example-Screen](https://github.com/mrgriffin/pokeemerald/commit/1c945ec4d563db3720138473709cab6c13162372) (by **MrGriffin**)

> If you've got your footing or prefer to poke around on your own, this is an excellent reference by MrGriffin which also serves as a sample ui. On the surface (in-game) it serves as a pokemon party selection screen, but in the code it can help you find your way around sprites, transitions, cursor movement, animated backgrounds, and other fun tricks. It even comes with some helpful hints along the way! Highly recommend.

***