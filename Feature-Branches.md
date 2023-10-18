# What's the Feature Branch wiki?
First, if you want to skip to the Feature Branches, [click here!](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#feature-branch-quick-lookup)

This wiki page maintains a list of feature branches along with descriptions of what they are and links to the branches themselves. Feature branches are essentially publicly available pokeemerald or pokeemerald-expansion forks that have isolated new features, so they can be more easily incorporated into other projects. Please also see the lists of feature branches in the [Tutorials](https://github.com/pret/pokeemerald/wiki/Tutorials) and [Feature Branches](https://github.com/pret/pokeemerald/wiki/Feature-Branches) sections of the [Pokeemerald wiki](https://github.com/pret/pokeemerald/wiki), as we won't be duplicating material here.


# How is it organized?
The Feature Branches are organized by developers, and each feature branch links to the branch on the developer's GitHub page where it can be accessed. Please use the Feature Branch Quick Lookup to browse a list of the branches available through this repository.


# How do I pull a feature branch?
You use `git remote add` and `git pull` commands to pull in a feature branch.

That is,
`git remote add Pawkkie https://github.com/Pawkkie/pokeemerald-expansion`

Here, you can replace `Pawkkie` and his GitHub link with other feature branch developers', but you can't use the same remote name for another repo.

`git pull Pawkkie start-menu-clock`

Here, you can replace `start-menu-clock` (and `Pawkkie`) with the branch (and remote) you want, from any GitHub, but they should be added as a remote.


# Feature Branch List
- [**Pawkkie**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#pawkkie)
  * [Start Menu Clock](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#start-menu-clock)
  * [Ability Changer](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#ability-changer)
  * [Gen 1 Crit Chance](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#gen-1-crit-chance)
  * [Overworld Character Shadows](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#overworld-character-shadows)

- [**ShinyDragonHunter**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#shinydragonhunter)
  * [DayNight](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#daynight)
  * [Gameboy Sounds](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#gameboy-sounds)
  * [Trainer Voices](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#trainer-voices)


- [**PCG**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#pcg)
  * [New Evolution Methods](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#new-evolution-methods)
  * [Move Info](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#move-info)

- [**Voluptua**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#Voluptua)
  * [Town Map port](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#Town-Map-port)

- [**psf**](https://github.com/PokemonSanFran/pokeemerald_temp)
  * These are all links to the appropriate pages of psf's wiki. His documentation is fantastic, we won't be expanding on it here.
  * [No Whiteout After Player Loss](https://github.com/PokemonSanFran/pokeemerald_temp/wiki/No-Whiteout-After-Player-Loss)
  * [pokevial](https://github.com/PokemonSanFran/pokeemerald_temp/wiki/pokevial)
  * [QoL-Field-Moves](https://github.com/PokemonSanFran/pokeemerald_temp/wiki/QoL‐Field‐Moves)
  * [Unbound Quest Menu](https://github.com/PokemonSanFran/pokeemerald_temp/wiki/Unbound-Quest-Menu)

- [**merrp**](https://github.com/aarant/pokeemerald?tab=readme-ov-file#pokémon-emerald)
  * merrp has branches that include several features all at once. Check their README for details. Followers, dynamic palettes, a day night system, and custom lighting are all available, though you often need to get many of them at once.

- [**Dynamic Palettes**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#Dynamic-Palettes)
  * [Exposeed's Original Dynamic Palettes (outdated)](https://github.com/ExpoSeed/pokeemerald/tree/dynamic-ow-pals)
  * [AsparagusEduardo's Updated Dynamic Palettes](https://github.com/AsparagusEduardo/pokeemerald/tree/RHH/concept/DynamicOWPals)

- [**Yak Attack**](https://github.com/Petuuuhhh/pokeemerald)
  * [Vanilla port of pokeemerald-expansion 1.6.1's CalculateMoveDamage](https://github.com/Petuuuhhh/pokeemerald/tree/CalculateMoveDamage)

- [**KyuZee**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#KyuZee)
  * [Speed Up Held Item Animation](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#speed-up-held-item-animation)

- [**redsquidz**](https://en.wikipedia.org/wiki/Squid)
  * [UI and Menu Help](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#ui-and-menu-help)

- [**Leonix**](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#Leonix)
  * [Talk and Think Icon](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#talk-and-think-icon)

# Feature Branch Details

## Pawkkie
GitHub Repo: https://github.com/Pawkkie/pokeemerald-expansion

### [Start Menu Clock](https://github.com/Pawkkie/pokeemerald-expansion/tree/start-menu-clock)
Adds a clock that tracks the in-game time to the start menu, as seen below. See the branch for details.

![start_menu_clock](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/61a7e694-7891-4da6-89c3-7727d18eea6f)


### [Ability Changer](https://github.com/Pawkkie/pokeemerald-expansion/tree/ability-changer)
Adds a new Abili-Change item that acts as an Ability Capsule and an Ability Patch in one, letting the player select either ability. Handles 1 and 2 ability mons appropriately.

https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/b6a53e0a-c06b-4f39-9e3c-6b14706f47b0

### [Gen 1 Crit Chance](https://github.com/Pawkkie/pokeemerald-expansion/tree/gen1_crit_chance)
Makes crit chance behave as it did in Gen 1 according to [Bulbapedia](https://bulbapedia.bulbagarden.net/wiki/Critical_hit#Probability), but fixes Focus Energy to scale up by 4 instead of down by 4 as that was a bug in vanilla. This branch was requested by someone in the community who isn't familiar with programming, so it's designed to be very easy to edit the scaling values as you see fit, they're all defined right at the top of the new function.

Just set `B_CRIT_CHANCE_GEN_1` to FALSE instead of TRUE if you'd like to disable the behaviour for whatever reason.


### [Overworld Character Shadows](https://github.com/Pawkkie/pokeemerald-expansion/tree/overworld-character-shadows)
Both of the implementations here have bugs. Up to you whether the bugs are worth it. Feel free to iterate on the branches and post fixed versions!

This combines Disturbo's overworld shadows [branch](https://github.com/NotToDisturb/pokeemerald/compare/master...shadows) with fixes and updates from merrp's lighting [branch](https://github.com/aarant/pokeemerald?tab=readme-ov-file#pokémon-emerald), isolated as best I can. Dynamic palettes is not required, but the shadows are disabled in sandstorms and fog due to visual bugs I'm unable to fix.

Thanks to Number52 for also pointing out that darkness, such as Granite Cave and Brawly's gym, is entirely turned off by using this branch. I have no idea why.

An alternative is [my attempt](https://github.com/Pawkkie/pokeemerald-expansion/tree/merrp-ows-shadows) to isolate just merrp's overworld shadows, which works in most places but there are some reflection bugs without using their dynamic palettes system. This breaks for me in my hack project where I'm using a dynamic palettes system and a day-night system that aren't merrps.

Your mileage may vary for either of these.

Changing BASE_SHADOW_INTENSITY will let you get darker or lighter shadows. The ones in this image are 14 (almost as faint as possible).

![image](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/48ab48a4-6cd4-4a01-9cd9-e4ae609f40cb)

***

## ShinyDragonHunter
Github Repo: https://github.com/ShinyDragonHunter/pokeemerald

### [DayNight](https://github.com/ShinyDragonHunter/pokeemerald/tree/DayNight)
Updated Sierra's DayNight branch to be compatible with pokeemerald. This branch requires some additional setup depending on your use case.

![Morning](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/aa3ce308-a9e6-4379-b281-8961d8b1999e)
![Day](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/6f9b0cd5-0139-4305-80d8-103137d3fdf9)
![Night](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/e8acbcef-bfdb-4767-b0a8-1dcd9116cfd5)

**Yellow Water Fix:**

The DNS adds the yellow lighting by overriding a palette slot, in this case the slot for the blue used in windows and also the water.
There's an equivalent blue in another palette, so you just change the tiles you want to stay blue to use the other palette.
![FixingYellow](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/e8b7afff-fe70-4d4a-96d0-ad9b59a8cdf4)

**Palette Overrides:**
```
const struct PaletteOverride gTilesetPalOverrides_Petalburg[] =
{
    {
        .slot = 6,
        .startHour = HOUR_NIGHT,
        .endHour = HOUR_MORNING,
        .palette = sTilesetPalOverride_Petalburg06_08,
    },
    {
        .slot = 8,
        .startHour = HOUR_NIGHT,
        .endHour = HOUR_MORNING,
        .palette = sTilesetPalOverride_Petalburg06_08,
    },
    OVERRIDES_END
};
```

Basically, you need to make a palette override entry for the tileset.
`.slot` is the tileset palette it's overriding, `startHour` is the starting hour of when the override is loaded, `.endHour` is the hour of which said override unloads and `.palette` is the palette itself.

```
JASC-PAL
0100
16
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
229 229 163
196 196 106
0 0 0
0 0 0
0 0 0
0 0 0
0 0 0
```

And with your override palette itself, whatever isn't 0 0 0, will be applied to the palette it's overriding.

```
const struct Tileset gTileset_Petalburg =
{
    .isCompressed = TRUE,
    .isSecondary = TRUE,
    .tiles = gTilesetTiles_Petalburg,
    .palettes = gTilesetPalettes_Petalburg,
    .metatiles = gMetatiles_Petalburg,
    .metatileAttributes = gMetatileAttributes_Petalburg,
    .callback = InitTilesetAnim_Petalburg,
    .paletteOverrides = gTilesetPalOverrides_Petalburg,
};
```

And then you update the respective tileset header.

**Dynamic Palettes Compatibility:**

There are some functionality conflicts when integrating this DNS with dynamic palettes that need to be sorted out. I'd (Pawkkie) recommend using an updated version of the Exposeed dynamic palettes for now, and I'm personally using AsparagusEduardo's updated version [here](https://github.com/AsparagusEduardo/pokeemerald/tree/RHH/concept/DynamicOWPals), and [here's](https://github.com/Pawkkie/pokeemerald-expansion/commit/e575037f7ff6cdc554f1ea35e43b5b995edeadce) my commit merging it into my project initially.

In `field_effect_scripts.s`:
```diff
gFieldEffectScript_SandPile::
-	field_eff_loadfadedpal_callnative gSpritePalette_GeneralFieldEffect0, FldEff_SandPile
+	field_eff_loadfadedpaldaynight_callnative gSpritePalette_GeneralFieldEffect0, FldEff_SandPile
	field_eff_end
```

In `event_object_movement.c`:
```diff
static u8 LoadSpritePaletteIfTagExists(const struct SpritePalette *spritePalette)
{
    if (IndexOfSpritePaletteTag(spritePalette->tag) != 0xFF)
        return 0xFF;
-    return LoadSpritePalette(spritePalette);
+    return LoadSpritePaletteDayNight(spritePalette);
}
```

In `field_effect_helpers.c`:
```diff
void LoadSpecialReflectionPalette(struct Sprite *sprite)
{
    u32 R, G, B, i;
	u16 color;
	u16* pal;
	struct SpritePalette reflectionPalette;
	
	CpuCopy16(&gPlttBufferUnfaded[0x100 + sprite->oam.paletteNum * 16], gReflectionPaletteBuffer, 32);
	pal = gReflectionPaletteBuffer;
	for (i = 0; i < 16; ++i)
	{
		color = pal[i];
		R = GET_R(color) + 8;
		G = GET_G(color) + 8;
		B = GET_B(color) + 16;
		if (R > 31) R = 31;
		if (G > 31) G = 31;
		if (B > 31) B = 31;
		pal[i] = RGB(R, G, B);
	}
	reflectionPalette.data = gReflectionPaletteBuffer;
	reflectionPalette.tag = GetSpritePaletteTagByPaletteNum(sprite->oam.paletteNum) + 0x1000;
-	LoadSpritePalette(&reflectionPalette);
+	LoadSpritePaletteDayNight(&reflectionPalette);
	sprite->oam.paletteNum = IndexOfSpritePaletteTag(reflectionPalette.tag);
	UpdatePaletteGammaType(sprite->oam.paletteNum, GAMMA_ALT);
	UpdateSpritePaletteWithWeather(sprite->oam.paletteNum);
}
```

**Tinting Battle Backgrounds:**

Add `#include "day_night.h" to the top of `src/battle_bg.c`, and then swap out `LoadCompressedPalette` for `LoadCompressedPaletteDayNight` in the appropriate `DrawMainBattleBackground` cases.

Here's an example, again in the `DrawMainBattleBackground` function:
```diff
        case MAP_BATTLE_SCENE_NORMAL:
            LZDecompressVram(sBattleTerrainTable[gBattleTerrain].tileset, (void *)(BG_CHAR_ADDR(2)));
            LZDecompressVram(sBattleTerrainTable[gBattleTerrain].tilemap, (void *)(BG_SCREEN_ADDR(26)));
-           LoadCompressedPalette(sBattleTerrainTable[gBattleTerrain].palette, BG_PLTT_ID(2), 3 * PLTT_SIZE_4BPP);
+           LoadCompressedPaletteDayNight(sBattleTerrainTable[gBattleTerrain].palette, BG_PLTT_ID(2), 3 * PLTT_SIZE_4BPP);
            break;
```

**Tinting Weather:**

There are two changes that are needed to tint all weather, one to tint weather using unique palettes (sandstorm etc.) and one to tint weather using the generic fog palette (rain / snow / etc. all use this). Tinting the former is the usual swap; in `LoadCustomWeatherSpritePalette`, swap `LoadSpritePalette` for `LoadSpritePaletteDayNight`.

Tinting the latter is a recent discovery at least to my (Pawkkie) and ShinyDragonHunter's knowledge, so we'd like to add a disclaimer that while I haven't found any issue since discovering it, some certainly may be present.

In `field_weather.c`, add `#include da_night.h` to the top of the file. In `StartWeather`, change `CpuCopy32(gFogPalette, &gPlttBufferUnfaded[OBJ_PLTT_ID(index)], PLTT_SIZE_4BPP);` to `LoadPaletteDayNight(gFogPalette, OBJ_PLTT_ID(index), PLTT_SIZE_4BPP);`. Again if you find this results in any strange visual bugs, let us know! We aren't away of any at present but this is very new and relatively untested.


### [GameBoy Sounds](https://github.com/ShinyDragonHunter/pokeemerald/tree/GameboySounds)
Adds GB music from GSC games.

(TODO: add a video)

### [Trainer Voices](https://github.com/ShinyDragonHunter/pokeemerald/tree/TrainerVoices)
Adds a new feature for trainer voices.

https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/6560c961-3e14-439e-a5e4-1de7b29ca2d9

***

## PCG
Github Repo: https://github.com/PCG06/pokeemerald

### [New Evolution Methods](https://github.com/PCG06/pokeemerald/tree/evolutions)
Adds additional evolution methods for regional variants, move specific gender evolution for Basculegion (doesn't take recoil into effect).
See gif below

![evolutions](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/50788285-e983-43af-934c-ebc597ab4c4f)

### [Move info](https://github.com/PCG06/pokeemerald/tree/battle-move-info)
Adds a feature in the battle UI where pressing R shows the move's base power, accuracy and contact/no contact.

With Modified Calc

![with-modified-calc](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/802ff6b8-5192-496b-a8e0-fe821635a8f0)

Without Modified Calc

![without-modified-calc](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/657afa9c-f659-472b-8c7c-925d6e4cd646)

***

## Voluptua

### [Town Map port](https://github.com/Voluptua/pokeemerald/tree/expansion-town-map)
Adds the town map item functionality to the pokeemerald-expansion. Instead of bringing you back to the bag when you leave the town map UI, it brings you back to the field.

[2023-09-24 19-06-58.mp4](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/80710668/68ab73ab-918f-445b-ae93-b234d7ae5e69)

***

## Dynamic Palettes

From the [Pokeemerald wiki](https://github.com/pret/pokeemerald/wiki/Feature-Branches#dynamic-ow-pals), "Adds a system to load and unload overworld palettes based on what is on screen, instead of keeping all overworld palettes loaded at once. This enables you to be much more flexible about overworld palettes.

Credits: Slawter666, Xhyzi, ShantyTown, ExpoSeed, UltimaSoul, ShinyDragonHunter"

There's been a lot of iteration on the publicly available dynamic palette system over the years. Here I'm going to link what I understand to be the [original](https://github.com/ExpoSeed/pokeemerald/tree/dynamic-ow-pals) by Exposeed, as they deserve credit, though it's quite outdated and I don't recommend its use. Instead I'd recommend using AsparagusEduardo's [updated Dynamic Palettes](https://github.com/AsparagusEduardo/pokeemerald/tree/RHH/concept/DynamicOWPals), which is much more up to date. If you're having a hard time merging, here's [my commit](https://github.com/Pawkkie/pokeemerald-expansion/commit/e575037f7ff6cdc554f1ea35e43b5b995edeadce) of merging it into my own project.

Also, if you're using ShinyDragonHunter's update of Sierra's day / night system, you'll need to make some adjustments for compatibility. See [the Day/Night section](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/Feature-Branches#daynight) for details.

## KyuZee
### Speed Up Held Item Animation
This isn't a branch, just a quick change. This speeds up the animation by just using the last part of it rather than the entire thing, as seen below.

https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/61265402/5fed025c-e187-411e-8a62-84718b7ff80f

To implement the change, in `data/battle_anim_scripts.s`:
```diff
General_HeldItemEffect:
	loadspritegfx ANIM_TAG_THIN_RING
-	loadspritegfx ANIM_TAG_SPARKLE_2
	delay 0
-	playsewithpan SE_M_TAKE_DOWN, SOUND_PAN_ATTACKER
-	createvisualtask AnimTask_RotateMonToSideAndRestore, 2, 16, 128, ANIM_ATTACKER, 2
-	waitforvisualfinish
-	playsewithpan SE_M_TAKE_DOWN, SOUND_PAN_ATTACKER
-	createvisualtask AnimTask_RotateMonToSideAndRestore, 2, 16, 128, ANIM_ATTACKER, 2
-	waitforvisualfinish
-	playsewithpan SE_M_TAKE_DOWN, SOUND_PAN_ATTACKER
-	createvisualtask AnimTask_RotateMonToSideAndRestore, 2, 16, 128, ANIM_ATTACKER, 2
-	waitforvisualfinish
-	playsewithpan SE_M_MORNING_SUN, SOUND_PAN_ATTACKER
-	call GrantingStarsEffect
-	waitforvisualfinish
	playsewithpan SE_SHINY, SOUND_PAN_ATTACKER
	createsprite gSimplePaletteBlendSpriteTemplate, ANIM_ATTACKER, 2, F_PAL_ATTACKER, 3, 7, 0, RGB(17, 31, 25)
	createsprite gThinRingExpandingSpriteTemplate, ANIM_ATTACKER, 3, 0, 0, 0, 0
	waitforvisualfinish
	end
```
***

## redsquidz

### UI and Menu Help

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

## Leonix
### [Talk And Think Icon](https://github.com/TheLeonix/Pokeemerald-Expansion-TalkAndThink)
T&T is a Feature Branch of Pokeemerald Expansion that adds 2 emotes to use before your msgbox!
![alt text](https://i.imgur.com/R2k2Jxx.png) ![alt text](https://i.imgur.com/7KI6cVU.png)

**How to use:**

First you have to create the movement.
Go in any scripts.inc file and do this:
![alt text](https://i.imgur.com/Q5KirLJ.png)

Then you have two methods to use the emote: 
1) a combo of applymovement and msgbox, the good ol'method
![alt text](https://i.imgur.com/01JTzam.png)

          A bit long isn't it? lets see method 2
2) Using the macro added by me in this Branch! its called msgboxEmote, and you can insert the values for the applymovement and msgbox directly here!
![alt text](https://i.imgur.com/0y20PJ9.png)

WOAH! Already done!
For the first parameter you pass the id, the second one is the movement and the third one is the text!

If you need support for this, want to give an opinion on this Branch for improvements or fixes or simply want to say hello, you can contact me in the discord DMs at the nickname theleonix or you can find me in the RH Hideout discord server!

