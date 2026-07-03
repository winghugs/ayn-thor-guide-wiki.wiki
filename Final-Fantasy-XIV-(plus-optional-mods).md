_This will not work through the steam version, you will need to add it as a custom game._

## Getting the game to run at all
* Make sure you have GameNative updated to latest
* Copy all of your FFXIV install files to somewhere on your Thor or SD card.
* In GameNative, tap the + icon at the top right to add a custom game, and choose your FFXIV game folder. The folder you select should have "game" and "boot" in it.
* Edit the container
* Set the exe to ffxivboot64.exe. You can use these settings:
  * Proton: Proton 10 arm
  * Resolution: 720p
  * Steam Type: Ultra Light
  * Graphics Driver: Wrapper v2
  * Driver Version: turnip26.2.0_R4
  * Display Renderer: SurfaceFlinger
  * Compatibility Mode: Off
  * DXVK Version: 2.7.1-1-gplasync-0
  * FEXCore Version: 2605
  * Box64 Version: 0.4.2
  * Box64 Preset: Performance
  * FEXCore Preset: Extreme
  * Video Memory Size: 4096
  * MESA_SHADER_CACHE_MAX_SIZE: 2048

And that's it! Game should launch. If you want mods or autologin, keep going.

## XIVLauncher
* Grab both the x86 and x64 versions of VCRedist from here: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version
* Run both installers in your container
* Install the Windows version of XIVLauncher to your Windows or Linux version, and just grab all the files for it. You will want to place them in their own folder on the A: drive so that GameNative sees the exe you'll switch to
* You can set the exe to xivlauncher.exe in GameNative now - there will be an initial setup, you can ignore any errors you get.
* If you do not want mods, turn of dalamud. And you're done!
* If you do want mods, keep dalamud enabled - when you launch the game and log in, you'll get errors that make it look like it failed to launch. Just hit "close" and then on the second error, also hit close. Close out of XIVLauncher when the window pops up again, and wiait. Eventually the game will load anyway, with dalamud loaded and mods working.
