This a feature branch that improves the Vanilla Emerald summary screen.

[Repo Link. (Click here to go to the repo page)](https://github.com/KaixerRealNewAcc/pokeemerald-expansion/tree/Expanded-Summary-Screen-Branch)

If you have any questions or suggestions for this Free Use Branch you can DM @kaixertm on Discord or ping @kaixertm in the Team Aqua Hideout server
and I will get back too you as soon as possible. (I do work a lot so please don't spam DM or spam ping me if I'm not online, thanks.)

There's also some graphics changes to make the summary screen more pleasing on the eye, such as:
- New Type Icons. (Can be turned off by turning P_SUMMARY_SCREEN_NEW_TYPE_ICONS to FALSE)
- Pokémon sprites portrait looks more clean.
- shadow sprites.
- And Much more.

![type icons and portrait preview](https://github.com/user-attachments/assets/7010d8e6-da23-4789-bb3e-71e8b2658b7a)
***

## Configs:
For those who are wondering these, "Configs" are in `include/config/summary.h`.

- `P_SUMMARY_SCREEN_MON_SHADOWS` config:
  - Adds a shadow of the Pokémons sprite in the summary screen.
  - You can change the pallete of the shadow sprite using `MON_SHADOWS_PALLETE` and the shadow pallete defines `LIGHT_GRAY_PAL`, `BLACK_PAL`, `DEFAULT_PAL`.
  - You can also change the offset of the X Position or Y Position, by change the value of the defines `MON_SHADOWS_X` or `MON_SHADOWS_Y`.

![pokeemerald-17](https://github.com/user-attachments/assets/abc6f590-7d40-4c65-9d6f-970d30006ea5)![pokeemerald-16](https://github.com/user-attachments/assets/eeddccef-1cc0-4949-a252-fd0c8b0d2e26)![pokeemerald-18](https://github.com/user-attachments/assets/244c4416-6059-43bc-82fa-690f3a14de61)

- `P_SUMMARY_SCREEN_EXPAND_ABILITY_DESCRIPTION` config:
  - this config makes it so you can have ability descriptions up till 96 char by default can be changed, by changing `MAX_ABILITY_DESCRIPTION_LENGTH `to higher or lower.
  - More info about the defines used by `P_SUMMARY_SCREEN_EXPAND_ABILITY_DESCRIPTION` can be found in `config/summary.h`.

![pokeemerald-20](https://github.com/user-attachments/assets/c4c31e7f-49a9-4f6b-8237-439d2e7a097f)
![pokeemerald-19](https://github.com/user-attachments/assets/278a539a-e626-48ee-b2bb-60ec23db12bb)

- `P_SUMMARY_SCREEN_EXPAND_MOVE_DESCRIPTION` config:
  - this config makes it so you can have move descriptions up till 96 char by default can be changed, by changing `MAX_MOVE_DESCRIPTION_LENGTH`to higher or lower.
  - More info about the defines used by `P_SUMMARY_SCREEN_EXPAND_MOVE_DESCRIPTION` can be found in `config/summary.h`.

![pokeemerald-21](https://github.com/user-attachments/assets/5d05ef8a-a02b-4c30-8838-b6d37d0653ff)
![pokeemerald-22](https://github.com/user-attachments/assets/7f34ee50-1e04-4d80-9858-10743077a083)

- `P_SUMMARY_SCREEN_ABILITY_DESCRIPTION_FONT_CHANGE` config:
  - this config makes it so if you do decide to not use `P_SUMMARY_SCREEN_EXPAND_ABILITY_DESCRIPTION` one line desc will use a smaller font the bigger the ability desc is.

![pokeemerald-23](https://github.com/user-attachments/assets/1c807846-3d95-43e9-a1b1-074a30a01418)
![pokeemerald-24](https://github.com/user-attachments/assets/6b595c6d-68f9-473c-a075-0193967e43ea)

- `P_SUMMARY_SCREEN_ABILITY_COLOR` config:
  - if the Pokémon has a hidden ability, the name of the hidden ability turns into a red color.
    - Can be changed easily with `ABILITY_COLOR_VALUE`.

![pokeemerald-26](https://github.com/user-attachments/assets/2bd97ac7-ee21-4702-9e02-f7fa8b530357)
![pokeemerald-25](https://github.com/user-attachments/assets/ff60a237-18fd-42ab-a340-8f0509094b8b)

- `P_SUMMARY_SCREEN_BACKGROUND_COLOR` config:
  - if the Pokémon is shiny, the background of the summary screen will change to a gold & purple color.
    - Can be changed easily with `BACKGROUND_COLOR_VALUE`.

![pokeemerald-26](https://github.com/user-attachments/assets/2bd97ac7-ee21-4702-9e02-f7fa8b530357)
![pokeemerald-26](https://github.com/user-attachments/assets/1312a6f9-992f-4efc-8eb0-81a481ad1057)

- `P_SUMMARY_SCREEN_ITEM_ICON` config:
  - if the Pokémon is holding an item, the item icon will show up next to the item name in the summary screen.

![pokeemerald-0](https://github.com/user-attachments/assets/dc47c48d-e51b-4cd6-8d91-8e854de7c10e)
![pokeemerald-1](https://github.com/user-attachments/assets/c2a2a821-c4c3-4e97-9d45-42736c3b97e1)

- `P_SUMMARY_SCREEN_SHOW_CONTEST_MOVES` config:
  - if `P_SUMMARY_SCREEN_SHOW_CONTEST_MOVES` = FALSE, the contest moves page will not show up and will not be accessible.

- `P_SUMMARY_SCREEN_MON_IDLE_ANIMS` config:
  - if `P_SUMMARY_SCREEN_MON_IDLE_ANIMS` = TRUE, the animation of the Pokémon will replay every certain amount of frames which you can change.
    - `P_SUMMARY_SCREEN_MON_IDLE_ANIMS_FRAMES` is the define which hold the amount of frames, which is 300 by default. 
      - (its 100 frames in the GIF, cause I can't be bothered to wait at 4 am, LMAO.)

![d](https://github.com/user-attachments/assets/c435fbbf-f9ed-4923-908d-e206b0115298)
