Making a custom start menu can be exciting (at least it was for me!). I also made one that is open source:\
![debug](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/80710668/d53a6fef-40fb-4493-98bc-361bb09a5f3a)
![debug](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/assets/80710668/b4692d2d-a9ca-42ce-999d-fbaf8e126b19)

I mean the UI looks awesome, but the code doesn't :P
This UI has the following issues: 
 - It is not extendable, meaning you can't really add a new start menu option to it
 - If you want to replace a start menu option, you have to reposition each icon
 - You basically can't reorder the start menu options without spending a tremendous amount of time

_Simplified: The start menu is hard coded for vanilla pokeemerald!_

# List of what I wish I had known before making this UI:
 - **You don't want to cleanup the overworld before entering the UI**
 - **You don't want to cleanup every background or sprites when leaving the UI**
 - **You have to copy the save window code from `src/start_menu.c` if you are creating the start menu from scratch**
 - **Menu options can be in different order, depending on if you have e.g. a Pokemon or the Pokenav**
 - **When using sprites, make sure that they'll show properly with DNS, Dynamic OW Palettes and Scanline-Effects such as caves that require flash**
 - **Make sure that there's a normal start menu and the one in the safari zone**