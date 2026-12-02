<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/dba093aa-7ea0-4ebd-8bf1-d40c676ba304" />

_Created and written by Bivurnum_  
_Thanks to PurrfectDoodle, Faeling, and Dieb for graphics_

This feature allows the player to interact with the Pokemon battle sprites in a similar way to Pokemon Amie and Pokemon Refresh. Using the cursor hand, they can pet and feed their Pokemon. Different Pokemon can have different interactions; for example, touching the fire on Charmeleon's tail causes the hand cursor to be burned. Where the Pokemon can be pet and where the special interactions occur can be customized for each species.

To merge the branch into your project, enter these two commands into the console:  
`git remote add Biv-expansion https://github.com/Bivurnum/pokeemerald-expansion`  
`git pull Biv-expansion amie-refresh`

Or if you want to apply the changes manually, you can find the comparison here:  
[https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.15.0...Bivurnum:pokeemerald-expansion:amie-refresh](https://github.com/rh-hideout/pokeemerald-expansion/compare/expansion/1.15.0...Bivurnum:pokeemerald-expansion:amie-refresh)

## Activating the Feature
You must set `AR_ENABLE_AMIE_FLAG` to a flag instead of `0`. Then you can use that flag in scripting to enable/disable accessing the feature from the party menu. Pressing the L button will activate Pokemon Amie for the currently highlighted Pokemon in the party menu. There is also an added graphic in the party menu to indicate to the player how to enter Pokemon Amie.

## Using the Feature
The player can move the cursor hand using the D-pad. Pressing the A button will interact with whatever the cursor hand is currently over. Holding the A button while moving the cursor hand over the Pokemon will pet it.

There are areas that Pokemon like to be pet and areas where they don't like to be pet. Petting them in a "good" area for long enough will make them happy, causing hearts to appear over their head. Petting them in a "bad" area for long enough will make them angry, making an anger emote appear. Different sounds play while petting to indicate a "good" or "bad" area.

Interacting with the Pokeblock case in the top left corner (or pressing the L button) will open the Pokeblock case, allowing you to choose from any available Pokeblocks. Pressing left or right on the D-pad allows you to scroll through the list. Pressing the A button will select the Pokeblock that the cursor hand is currently pointing at, allowing you to move that Pokeblock with the D-pad. Moving the Pokeblock into the Pokemon's feeding zone will make the Pokemon take bites out of the Pokeblock until it is gone. Once a Pokeblock is completely eaten, that Pokemon gains the effect of that Pokeblock, increasing its contest stats accordingly. Pressing the B button while holding a Pokeblock will put it back in the case and go back to the regular cursor hand.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/cd4f0c7e-b869-4d45-9a3a-cdec0d9d9113" />

Sometimes, the Pokemon will start facing away from the screen, seemingly oblivious to the player. Pressing the A button twice quickly will simulate tapping to get their attention. The Pokemon will then turn to face the screen and Pokemon Amie can be played like normal.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/9d2c4576-f63a-4e9c-9bfb-e277e80937c5" />

Interacting with the exit icon in the bottom left corner (or pressing the B button) will exit back to the party menu.

## Customizing the Feature
By default, all species only have a "good" petting area that covers the whole sprite. Any "bad" pet areas or special interactions must be customized.

I'll go through the process of adding custom pet and feed zones, using Charmeleon as an example.

First, you need to add a constant for your species in the appropriate enum at the top of [include/amie_refresh.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/amie-refresh/include/amie_refresh.h). Add to `AmiePetZones` for pet areas and special interactions. Add to `AmieFeedZones` for feeding areas.  
For Charmeleon, it looks like this:
```diff
enum AmiePetZones
{
    PET_ZONES_BASIC,
+   PET_ZONES_CHARMELEON,
    PET_ZONES_COUNT
};

enum AmieFeedZones
{
    FEED_ZONE_BASIC,
+   FEED_ZONE_CHARMELEON,
    FEED_ZONES_COUNT
};
```

Next, you need to define the areas you want in the arrays in [src/amie_refresh_zones.c](https://github.com/Bivurnum/pokeemerald-expansion/blob/amie-refresh/src/amie_refresh_zones.c). For the pet areas, you can enter up to five entries. Each species can only have one feed zone. Each area needs to have a type and a set of coordinates to define the area of interaction. Feed zones don't need a type.  
For Charmeleon, they look like this:
```diff
const struct AmieZone AmieRefreshPetZones[PET_ZONES_COUNT][NUM_AMIE_PET_AREAS] =
{
    [PET_ZONES_BASIC] =
    {
        {
            .type = PET_TYPE_NONE,
        },
    },
+   [PET_ZONES_CHARMELEON] =
+   {
+      { // Tail fire
+           .type = PET_TYPE_BURN,
+           .leftX = 150,
+           .rightX = 184,
+           .topY = 70,
+           .bottomY = 100,
+       },
+       { // Body
+           .type = PET_TYPE_GOOD,
+           .leftX = 70,
+           .rightX = 170,
+           .topY = 90,
+           .bottomY = 150,
+       },
+       { // Head
+           .type = PET_TYPE_GOOD,
+           .leftX = 70,
+           .rightX = 120,
+           .topY = 60,
+           .bottomY = 91,
+       },
+   }
};

const struct AmieZone AmieRefreshFeedZones[FEED_ZONES_COUNT] =
{
    [FEED_ZONE_BASIC] =
    {
        .leftX = 0,
    },
+   [FEED_ZONE_CHARMELEON] =
+   {
+       .leftX = 60,
+       .rightX = 110,
+       .topY = 90,
+       .bottomY = 120,
+   },
};
```
Each of these new zones defines the size of a rectangular area inside of which the selected behavior will occur. These zones can overlap, with the ones higher in the list taking precedent over the ones below.

Finally, you need to add your new zone(s) to the species info in their appropriate species info file. For example, Charmeleon's species info can be found in [src/data/pokemon/species_info/gen_1_families.h](https://github.com/Bivurnum/pokeemerald-expansion/blob/amie-refresh/src/data/pokemon/species_info/gen_1_families.h). They should look something like this:
```diff
        .teachableLearnset = sCharmeleonTeachableLearnset,
        .evolutions = EVOLUTION({EVO_LEVEL, 36, SPECIES_CHARIZARD}),
+       .amiePetZone = PET_ZONES_CHARMELEON,
+       .amieFeedZone = FEED_ZONE_CHARMELEON,
    },

#define CHARIZARD_SP_ATK (P_UPDATED_STATS >= GEN_2 ? 109 : 85)
```
That's all there is to it! Now Charmeleon will enjoy being pet everywhere, but the hand cursor will be burned on the tail fire.

### Special interactions
There are five different special interactions that you can give Pokemon.
- `PET_TYPE_BURN`: This interaction will cause the cursor hand to be burned and reset to its starting position.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/8ad38c86-46cb-4b5a-920e-acd5cfab1167" />

- `PET_TYPE_GOOP`: This interaction functions the same as a "good" pet area, but has the cursor get all goopy and move very slow.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/5cd8bd9f-8a90-476b-8dd4-8d896e7c936c" />

- `PET_TYPE_FREEZE`: This interaction causes the cursor hand to be frozen in place. Pressing any direction on the D-pad causes the cursor to shake. After the third shake, the cursor hand breaks out of the ice.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/66b691c3-168f-469b-a4be-d08e5c158233" />

- `PET_TYPE_SHOCK`: This interaction causes the cursor hand to become electrified and reset to its starting position.  
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/5cd90fbc-84b8-4b77-bccc-28a49b69a4b5" />

- `PET_TYPE_CUT`: This interaction causes the cursor hand to be injured, making bandages appear and then resetting to its starting position.
<img width="480" height="320" alt="amie_showcase_1" src="https://github.com/user-attachments/assets/aaee477b-908a-49c2-ab41-7d9673ecab55" />

## Notes
- There are species in expansion that do not have second animation frames. This can cause them to glitch out visually when they animate.
- There is currently a bug where the game can crash if you enter and exit Amie approximately 25 times without exiting the party menu.