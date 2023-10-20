This tutorial will show you how to make a new move.

I'm using RHH's pokeemrald Expansion for this tutorial, but it should work similarly with pokeemerald, too.

The only difference is how moves gettheir data in base pokeemerald.

In Expansion, bitfields are used.

In base pokeemerald, flags are used.

![jetsreamsingles](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/75729017/b0736cdc-a9f2-4305-82fe-33028e376c2a)

This tutorial will not feature creating new effects.


## Defining your move
All moves are defined in [`include/constants/moves.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/include/constants/moves.h)
Your moves.h file should have something like this.
```c
#define MOVE_PSYBLADE 827
#define MOVE_HYDRO_STEAM 828

#define MOVES_COUNT_GEN9 829
```
Now, you want to your define your new move right below the last move, and increment `MOVES_COUNT_GEN9`
```diff
#define MOVE_PSYBLADE 827
#define MOVE_HYDRO_STEAM 828
+#define MOVE_JETSREAM 829

-#define MOVES_COUNT_GEN9 829
+#define MOVES_COUNT_GEN9 830
```
## Move name
Moves are given their names in [`src/data/text/move_names.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/src/data/text/move_names.h)

Now, you can place it anywhere, but for the sake order, lets place it right under `MOVE_HYDRO_STEAM`

```diff
[MOVE_HYDRO_STEAM] = _("Hydro Steam"),
-};
+[MOVE_JETSTREAM] = ("Jetstream"),
+};
```
If you are using pokeemerald Expansion, you need to paste the same line again under the other definition of `[MOVE_HYDRO_STEAM] = _("Hydro Steam")` because of [expanded move names](https://github.com/rh-hideout/pokeemerald-expansion/blob/70985ed3d6898d8a5f34757485679843e9febbef/include/config/battle.h#L188), but its not a necessity.

## Move description
Moves are given their description in [`src/data/text/move_descriptions.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/src/data/text/move_descriptions.h)

```diff
static const u8 sHydroSteamDescription[] = _(
    "This move's power increases\n"
    "under harsh sunlight.");

+ static const u8 sJetstreamDescription[] = _(
+    "Shoots a stream of air.\n"
+    "High critical-hit ratio.");


const u8 gNotDoneYetDescription[] = _(
    "This move can't be used. Its\n"
    "effect is in development.");
```


## Move data

Now, you have to give data to your new move which you just defined.

There are two types of data for moves.

Battle data and Contest data.

### Battle data
Battle data for moves is stored in [`src/data/battle_moves.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/src/data/battle_moves.h)

Let's define our move's data right under `MOVE_HYDRO_STEAM`
```diff
    [MOVE_HYDRO_STEAM] =
    {
        .effect = EFFECT_HYDRO_STEAM,
        .power = 80,
        .type = TYPE_WATER,
        .accuracy = 100,
        .pp = 15,
        .secondaryEffectChance = 0,
        .target = MOVE_TARGET_SELECTED,
        .priority = 0,
        .split = SPLIT_SPECIAL,
        .zMoveEffect = Z_EFFECT_NONE,
    },

+    [MOVE_HYDRO_STEAM] =
+    {
+        .effect = EFFECT_HYDRO_STEAM,
+        .power = 80,
+        .type = TYPE_WATER,
+        .accuracy = 100,
+        .pp = 15,
+        .secondaryEffectChance = 0,
+        .target = MOVE_TARGET_SELECTED,
+        .priority = 0,
+        .split = SPLIT_SPECIAL,
+        .zMoveEffect = Z_EFFECT_NONE,
+    },
+
```

You can also give additional effects to the move, such as higher crit rate, banned by instruct and metronome, priority, etc..
Over here, I've given the move a higher crit rate.

### Contest data
Contest data for moves is stored [`src/data/contest_moves.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/src/data/contest_moves.h)

Now, if you don't care about contests at all, you can just do this.
```diff
[MOVE_HYDRO_STEAM] = {0}, // TODO
+[MOVE_JETSTREAM] = {0},
```

But, if you do care for contests, you can give your move some data

```c
[MOVE_JETSTREAM] =
    {
        .effect = CONTEST_EFFECT_HIGHLY_APPEALING,
        .contestCategory = CONTEST_CATEGORY_BEAUTY,
        .comboStarterId = 0,
        .comboMoves = {0},
    },
```

You can also add `.comboMoves` such as `COMBO_STARTER_PECK` or `COMBO_STARTER_POUND` and many more, check [`include/constants/contest.h`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/include/constants/contest.h)

## Move animations
Oh boy! Oh boy! Oh boy!

Move animations are a little complicated, and out of this tutorial's scope.

But let's see the basics.

You need to define your move animation right below the move you defined it under at the start. Definitions for animations go in [`data/battle_anim_scripts.s`](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/data/battle_anim_scripts.s)

```diff
.4byte Move_JETSTREAM
