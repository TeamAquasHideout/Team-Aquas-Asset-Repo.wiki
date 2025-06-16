# Useful Script Commands, Specials, and Macros

Here are some script commands, specials, or macros you may find useful.

# debugprint

_RavePossum_

## Usage

This is a script command to use debug printing from a script for convenience. You can print one string and one number or variable. The number/var is optional, but the string is required.

Default GF scripting usage examples:
```
debugprint LittlerootTown_Text_TownSign, VAR_LITTLEROOT_TOWN_STATE

debugprint LittlerootTown_Text_TownSign
```
Poryscript usage examples:
```
debugprint("YOUR MESSAGE HERE", VAR_LITTLEROOT_TOWN_STATE)

debugprint(LittlerootTown_Text_TownSign)

debugprint("YOUR MESSAGE HERE", 4)
```

The results will show up in the "INFO" section of mGBA's log.

## Implementation

Add the following.

`src/scrcmd.c`:
```c
bool8 ScrCmd_debugprint(struct ScriptContext *ctx)
{
    u16 num;
    const u8 *str = (const u8*)ScriptReadWord(ctx);
    u16 numOrVar = ScriptReadHalfword(ctx);

    if (str != NULL)
    {
        if (numOrVar != 65535)
        {
            num = VarGet(numOrVar);
            DebugPrintfLevel(MGBA_LOG_INFO, "%S, %u", str, num);
        }
        else
        {
            DebugPrintfLevel(MGBA_LOG_INFO, "%S", str);
        }
    }
    return FALSE;
}
```

`asm/macros/event.inc`:
```
	.macro debugprint str:req, numOrVar=65535
	.byte 0xXY
	.4byte \str
	.2byte \numOrVar
	.endm
```

`data/script_cmd_table.inc`
```
	.4byte ScrCmd_debugprint                        @ 0xXY
```

Like with all new script commands, add the table entry at the end of the list, and match up the byte number after the `@` sign with the value you put next to `.byte` in `event.inc`. `XY` is just a placeholder for that value.

# Random Egg Generation 
The following is a very specific special `FillBoxWithEggs` that generates valid, non duplicate Eggs by overwriting all slots in the PC. Since it checks for duplicates it is a very slow function. Free to use, no credit needed  
```C

static bool32 IsEggSpeciesInvalid(u32 eggSpecies)
{
    return eggSpecies == SPECIES_NONE
        || eggSpecies == SPECIES_DITTO
        || gSpeciesInfo[eggSpecies].baseHP == 0
        || gSpeciesInfo[eggSpecies].eggGroups[0] == EGG_GROUP_NO_EGGS_DISCOVERED
        || gSpeciesInfo[eggSpecies].eggGroups[1] == EGG_GROUP_NO_EGGS_DISCOVERED;
}

#define MAX_EGG_COUNT (30 * 14)
static bool32 WasEggAlreadyGenerated(u32 eggSpecies, u32 generatedEggs[])
{
    u32 species = GetEggSpecies(eggSpecies);
    for (u32 i = 0; i < MAX_EGG_COUNT; i++)
    {
        if (generatedEggs[i] == SPECIES_NONE)
            return FALSE;

        if (species == generatedEggs[i])
            return TRUE;
    }
    return FALSE;
}

static u32 GenerateSpeciesForEgg(u32 generatedEggs[])
{
    u32 eggSpecies;

    bool32 notFound = TRUE;
    while (notFound)
    {
        eggSpecies = GET_BASE_SPECIES_ID(RandomUniform(RNG_NONE, 0, NUM_SPECIES - 1));
        if (IsEggSpeciesInvalid(eggSpecies) || WasEggAlreadyGenerated(eggSpecies, generatedEggs))
            continue;
        notFound = FALSE;
    }

    return GetEggSpecies(eggSpecies);
}

static void CreateBoxEgg(struct BoxPokemon *mon, u16 species);
void FillBoxWithEggs(void)
{
    struct BoxPokemon egg;
    u32 speciesEgg = SPECIES_NONE;
    u32 generatedEggs[MAX_EGG_COUNT] = {SPECIES_NONE};
    u32 counter = 0;

    for (u32 boxId = 0; boxId < TOTAL_BOXES_COUNT; boxId++)
    {
        for (u32 boxPosition = 0; boxPosition < IN_BOX_COUNT; boxPosition++)
        {
            speciesEgg = GenerateSpeciesForEgg(generatedEggs);
            generatedEggs[counter++] = speciesEgg;
            CreateBoxEgg(&egg, speciesEgg);
            gPokemonStoragePtr->boxes[boxId][boxPosition] = egg;
        }
    }
}

static void CreateBoxEgg(struct BoxPokemon *mon, u16 species)
{
    u32 metLevel;
    enum PokeBall ball;
    u32 language;
    u32 isEgg;

    CreateBoxMon(mon, species, EGG_HATCH_LEVEL, USE_RANDOM_IVS, FALSE, Random32(), OT_ID_PLAYER_ID, 0);

    metLevel = 0;
    ball = BALL_POKE;
    language = LANGUAGE_ENGLISH;
    SetBoxMonData(mon, MON_DATA_POKEBALL, &ball);
    SetBoxMonData(mon, MON_DATA_NICKNAME, sJapaneseEggNickname);
    SetBoxMonData(mon, MON_DATA_FRIENDSHIP, &gSpeciesInfo[species].eggCycles);
    SetBoxMonData(mon, MON_DATA_MET_LEVEL, &metLevel);
    SetBoxMonData(mon, MON_DATA_LANGUAGE, &language);

    isEgg = TRUE;
    SetBoxMonData(mon, MON_DATA_IS_EGG, &isEgg);
}
#undef MAX_EGG_COUNT
```

# More

You can find more on the pret wiki: 
- Specials: https://github.com/pret/pokeemerald/wiki/Useful-Scripting-Specials
- Macros: https://github.com/pret/pokeemerald/wiki/Supplementary-Scripting-Macros