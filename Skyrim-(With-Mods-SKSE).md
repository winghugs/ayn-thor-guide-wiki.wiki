# Skyrim Setup

Effectively we're going to use Mod Organizer 2 on a different system, and then copy the loadout onto our device. This does require a PC of some kind that can run modded Skyrim - if you don't have one, you'll have to manually install mods which will work for smaller modlists, but ultimately I won't be covering that.

Temper your graphical expectations, expect to run the game with like SMIM on medium without being able to do much for textures and the like. Low performance friendly mods will still be fine, but I mostly run vanilla. I could not get ENB to work, and Community Shaders \*does\* work but fails to recompile shaders and so it takes 8 minutes to launch the game every single time, and you have to remove the old shaders to do so. I could not get them working (even though I really would like to.)

This also requires some extra space on your PC for staging your mods.

## Steps

### On your PC

* Get your loadout working on your PC with Mod Organizer 2, including any patches (like LOD or Nemesis.) Remember the things you had to manually install (SKSE, Part 2 Engine Fixes, etc) - Linux users can use [mo2-lint](https://github.com/Furglitch/modorganizer2-linux-installer) if they want an easier time getting MO2 running.
* Switch the executable to Explorer++, which will bring you to a data folder. (If you're on Linux, I've had better luck using the portable version of [DoubleCommander](https://github.com/doublecmd/doublecmd)
* Copy the contents of the data folder somewhere else, we're saving the state MO2 puts things in so that we can replicate it on the device. You can save space by not copying the Skyrim/DLC/Update data over, but doesn't really matter if you just do the whole thing.
* We need to grab a few files from the MO2 mod directory. This should be a folder structure with downloads, mods, profiles, etc. Find the profiles folder and grab plugins.txt, skyrim.ini, and skyrimprefs.ini to also transfer over.
* You might need to edit the .ini files to fit the resolution of your device. I found that SKSE only shows in borderless windowed mode, I would recommend using that. Copy all the files to your device, somewhere. Remember where you put them.

### On your device

*  Download the [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version) and put it with the files you're copying over. 
* Prepare any files you need to manually install (like SKSE) 
* Install Skyrim Special Edition through GameNative. I would recommend starting fresh. Settings will be per device. Proton 10 and 11 (ARM) both work for me, but Proton 11 fails to copy files for me so I would stick to 9 or 10 at least for setup. 
* In the "Drives" tab, add a new drive and point it to where you placed your files. If you put the files in your Downloads, you do not have to do this. 
* Run the game once to initialize it 
* Click on the settings after it's installed, and click on "Open Container" 
* Your game is mounted to the A drive. In those files, you'll find a \_CommonRedist folder. Open that > DirectX > Jun2010, and run DXSETUP.exe. 
* Copy the manually installed files directly into your game directory. Always hit yes to replace. If you plug in a keyboard/connect a bluetooth keyboard, you can hold the enter button and it'll automatically do it. (This will take a while) 
* Copy your Data files from your PC directly into the game's Data folder. 
* Copy the plugins.txt file into the AppData\\Local\\Skyrim Special Edition\\ folder - replace what's there if anything is there. 
* (Optional) Copy your skyrim.ini and skyrimprefs.ini into the Documents\\My Games\\Skyrim Speciaal Edition folder 
* Run the Visual C++ Redistributable you downloaded earlier and install it. 
* Exit the container. 
* Re-enter the container and try running skse64\_loader.exe in the game folder to make sure it launches fine. You can also load the launcher here if you need to adjust settings after the fact. 
* If it all looks good, go back to the settings and switch the executable launched to skse64\_loader.exe.

I have a pretty substaintial modlist, and I have heavier stuff like TrueHUD, Ultimate Dodge, SkyParkourv2, SmoothCam, QuickLoot, etc working. The only mods I've found that don't work in my list are Phantom Horse, Immersive Spell Learning - DEST, and the aforementioned Community Shaders. I have been really happy with what works and I don't feel like I'm getting a compromised modded experience.

Bonus - You can turn Skyrim into a dual screen game really easily with a few things. I do not want to play the game any other way now, not having to pause to menu is a revelation. You can install the server at [SkyrimWebSocket](https://github.com/andreyvelsk/SkyrimWebSocket/releases/latest) and get the app to connect to it at [SkyrimWebMonitor](https://github.com/andreyvelsk/SkyrimWebMonitor)

Happy modding!