# Getting Started Guide

This is more of a quick reference for folks who have a bit of experience. If you want something more in-depth and brand-new user friendly, I would recommend RGC's guide here: https://retrogamecorps.com/category/guides/

## Obtainium
Download and install Obtainium - https://github.com/ImranR98/Obtainium/releases

Obtainium is how you can get a bunch of emulators and tools - you don't have to use the google play store ever and can keep everything up to date very easily.
Grab the dual screen pack here: https://github.com/RJNY/Obtainium-Emulation-Pack/releases -
this will populate the list with everything you need.

For emulators I recommend the following:
* PS3 - aPS3e
* PS2 - NetherSX2-Patch
* 3DS - Azahar (also grab Citra MMJ in case a game runs too slow. hasn't happened to me)
* Gamecube/Wii - Dolphin
* Switch - Eden
* DS - MelonDualDS
* PSP - PPSSPP
* Vita - Vita3K
* GameNative - Steam/Epic Games Store/Any windows game
* Everything else - Retroarch

For cores in retroarch, you can just use whatever default your frontend recommends. I specifically use gpSP for GBA and Swanstation for PSX, but the defaults on those are fine too.

For other things listed in Obtanium I'd recommend the following:
* Cocoon - this is the 3DS style frontend I use, more on that later
* Moonlight - streaming to your handheld from your PC - the Thor has fantastic performance with streaming, and I highly recommend if you have a good wifi environment

Other nifty stuff:
* Syncthing-Fork - for transferring saves/roms/whatever automatically
* Mjolnir - multiple launcher setup or complete home button management
* Jarngreipr - choice-oriented bottom screen launcher for when i wanna use ES-DE or beacon for something more minimal than cocoon
* Bifrost - Syncs your LED lighting with the game or video that's on top
* EmuLnk - (used with retroarch) Reads the memory in the game you're playing to give you a bottom screen HUD. Is used for like, maps, pokemon, whatever. Really cool, just haven't messed with it.

## Speaker Quality Improvement
Grab OTPTweaks from Obtanium and install JamesDSP from there. Grab the audio fix rar from
here: https://github.com/ItsRetroPup/AYN-Thor-Tweaks/releases and apply it in in JamesDSP. It
will show up in the drop down menu to enable, and you'll want to disable it when you're using
headphones.


## Frontend Setup
I highly recommend Cocoon. I have not found anything nearly as feature rich and able to do everything you could want.
The tutorial will take you through everything. Y on the menu is your option button and your confirm button in the menus. You'll want a screenscraper account and a SteamGridDB api key for scraping art and what not. If an art that gets scraped is not what you want, you can edit it pretty easily by hitting Y on an item and then Edit.

Start > Cocoon settings for themes. There's a lot to play with, it's all pretty self explanatory - just
look around the options.

You can use the Steam-Shortcut-Generator app here to get steam games into cocoon: https://github.com/NaviVani-dev/Steam-Shortcut-Generator/releases
GameNative has an "export to frontend" button that I would also also recommend.

If you want a far more minimal launcher that both just kinda does everything for you and is very snappy, I really like beacon (which is in the play store) - you'd wanna use mjolnir and jarngreipr for bottom screen launcher should you go this route.

## Misc
* At very low brightness these OLED screens have something called "Mura" - where it looks like there's grainy things over your screen when you're looking at very dark environments. There's a setting in Thor settings in the menu to crush blacks that are that dark and stop it, but I just don't turn my brightness below 10-20% on the top screen.
* You can quick turn off the botton screen by holding the Ayn button.
* If you turn on app pinning in the android settings (Security > More settings) - you can slide a window down on the task manager to "lock" it so android doesn't kill it. Useful for switching apps or otherwise preventing your games from being killed when you go to use the screen for something else.
* If you get wobbly bottom touch inputs when the device is plugged in, it's an interference issue. Try a different charger or turn on direct power supply to use juice directly from the wall instead of trying to charge the battery while playing.