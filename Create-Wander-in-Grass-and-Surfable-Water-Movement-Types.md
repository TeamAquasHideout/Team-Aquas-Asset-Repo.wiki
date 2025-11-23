**Tutorial was written by _HashtagMarky_ using `pokeemerald-expansion v1.9.X`.**
***
This creates a movement type that will only allow object events to 'wander' on grass or surfable water tiles within a given range, perfect for overworld encounters.

![wanderingrass](https://github.com/user-attachments/assets/44fef733-4139-47e6-bdba-3dfbdb934a45)

> **Note**: This feature only prevents an object event wandering **_onto_** non-grass/surfable metatiles. Placing an object with this movement type will cause behaviour similar to `MOVEMENT_TYPE_LOOK_AROUND` if there is not a grass/surfable metatile for it to wander onto next to it. Examples are provided at the end of this tutorial.

# Defining a new movement
In `include/constants/event_object_movement.h`, add a new movement type, remembering to change the total movement count.

```diff
  #define MOVEMENT_TYPE_FOLLOW_PLAYER                    0x51
- #define NUM_MOVEMENT_TYPES                             0x52
+ #define MOVEMENT_TYPE_WANDER_IN_GRASS                  0x52
+ #define MOVEMENT_TYPE_WANDER_IN_WATER                  0x53
+ #define NUM_MOVEMENT_TYPES                             0x54
```

Then, head to somewhere in `include/event_object_movement.h` and add in these two declarations. Feel free to add them in individually with the movement type and movement step declarations respectively.
```diff
+ void MovementType_WanderInGrass(struct Sprite *);
+ u8 MovementType_WanderInGrass_Step4(struct ObjectEvent *, struct Sprite *);
+ void MovementType_WanderInWater(struct Sprite *);
+ u8 MovementType_WanderInWater_Step4(struct ObjectEvent *, struct Sprite *);
```

# Adding the movement
In `src/event_object_movement.c`, add these three lines to the end of their respective arrays.

```diff
  static void (*const sMovementTypeCallbacks[])(struct Sprite *) =
  {
  … … …
+ [MOVEMENT_TYPE_WANDER_IN_GRASS] = MovementType_WanderInGrass,
+ [MOVEMENT_TYPE_WANDER_IN_WATER] = MovementType_WanderInWater,
  };
```
```diff
  static const bool8 sMovementTypeHasRange[NUM_MOVEMENT_TYPES] = {
  … … …
+ [MOVEMENT_TYPE_WANDER_IN_GRASS] = TRUE,
+ [MOVEMENT_TYPE_WANDER_IN_WATER] = TRUE,
  };
```
```diff
  const u8 gInitialMovementTypeFacingDirections[] = {
  … … …
+ [MOVEMENT_TYPE_WANDER_IN_GRASS] = DIR_SOUTH,
+ [MOVEMENT_TYPE_WANDER_IN_WATER] = DIR_SOUTH,
  };
```

***
Then, still in `src/event_object_movement.c`, add the movement function itself.
```diff
+ movement_type_def(MovementType_WanderInGrass, gMovementTypeFuncs_WanderInGrass)
+
+ bool8 MovementType_WanderInGrass_Step4(struct ObjectEvent *objectEvent, struct Sprite *sprite)
+ {
+     u8 directions[4];
+     u8 chosenDirection;
+
+     memcpy(directions, gStandardDirections, sizeof directions);
+     chosenDirection = directions[Random() & 3];
+     SetObjectEventDirection(objectEvent, chosenDirection);
+     sprite->sTypeFuncId = 5;
+     if (!MetatileBehavior_IsPokeGrass(MapGridGetMetatileBehaviorAt(objectEvent->currentCoords.x + gDirectionToVectors[chosenDirection].x, objectEvent->currentCoords.y + gDirectionToVectors[chosenDirection].y))
+         || GetCollisionInDirection(objectEvent, chosenDirection))
+         sprite->sTypeFuncId = 1;
+
+     return TRUE;

+ movement_type_def(MovementType_WanderInWater, gMovementTypeFuncs_WanderInWater)
+
+ bool8 MovementType_WanderInWater_Step4(struct ObjectEvent *objectEvent, struct Sprite *sprite)
+ {
+     u8 directions[4];
+     u8 chosenDirection;
+
+     memcpy(directions, gStandardDirections, sizeof directions);
+     chosenDirection = directions[Random() & 3];
+     SetObjectEventDirection(objectEvent, chosenDirection);
+     sprite->sTypeFuncId = 5;
+     if (!MetatileBehavior_IsSurfableWaterOrUnderwater(MapGridGetMetatileBehaviorAt(objectEvent->currentCoords.x + gDirectionToVectors[chosenDirection].x, objectEvent->currentCoords.y + gDirectionToVectors[chosenDirection].y))
+         || GetCollisionInDirection(objectEvent, chosenDirection))
+         sprite->sTypeFuncId = 1;
+
+     return TRUE;
+ }
```

***
And then finally in `src/data/object_events/movement_type_func_tables.h` create the movement table by adding in the following.
```diff
+ u8 (*const gMovementTypeFuncs_WanderInGrass[])(struct ObjectEvent *, struct Sprite *) = {
+     MovementType_WanderAround_Step0,
+     MovementType_WanderAround_Step1,
+     MovementType_WanderAround_Step2,
+     MovementType_Wander_Step3,
+     MovementType_WanderInGrass_Step4,
+     MovementType_WanderAround_Step5,
+     MovementType_WanderAround_Step6,
+ };

+ u8 (*const gMovementTypeFuncs_WanderInWater[])(struct ObjectEvent *, struct Sprite *) = {
+     MovementType_WanderAround_Step0,
+     MovementType_WanderAround_Step1,
+     MovementType_WanderAround_Step2,
+     MovementType_Wander_Step3,
+     MovementType_WanderInWater_Step4,
+     MovementType_WanderAround_Step5,
+     MovementType_WanderAround_Step6,
+ };
```
> **Note**: Multiple movement steps were condensed into `MovementType_Wander_Step3` in `pokeemerald-expansion v1.9.2`. If you do not yet have these changes, replace it with `MovementType_WanderAround_Step3`.

# Results
And it's as easy as that. Simply set an objects movement type to `MOVEMENT_TYPE_WANDER_IN_GRASS` or `MOVEMENT_TYPE_WANDER_IN_WATER`, set it's maximum movement range, and enjoy restricting object events to only wandering into grass/surfable water!

![wanderingrass](https://github.com/user-attachments/assets/44fef733-4139-47e6-bdba-3dfbdb934a45)
![wanderingrass_beside](https://github.com/user-attachments/assets/a6a8d355-a30f-415b-95de-3a483e2e3f4d)
![wanderingrass_away](https://github.com/user-attachments/assets/3b8ef7fe-bdb7-4d9b-b184-531d006af772)
