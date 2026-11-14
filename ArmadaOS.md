ArmadaOS is a SteamOS-like Linux based operating system, utilizing Valve and that communities' work on Proton, FEX, and other ARM layers to allow for a seemless Steam Deck-like experience - with the added benefit of use of a second screen while in gaming mode for chat apps/browsers/file management/terminal/etc.
 
## Pros and Cons list compared to Android

**Pros**
* Significant responsiveness improvements over Android (input lag)
* Significantly less complex out-of-the-box experience
* Automatically switch performance profiles per-game, no manual toggling
* JamesDSP preset automatically switches, no manual toggling
* Less configuration needed for Steam games
* Easier and more performant online play
* More consistent steam cloud syncs
* Robust Decky ecosystem for customization and function
* Background services like Syncthing, Tailscale, and JamesDSP are significantly improved and don't require babysitting
* Full desktop mode available
* More consistent performance
* More consistent sleep behavior
* Exceptional sleep battery (I measured ~0.5% per hour)
* Easier mod installation
* Can run Linux native games
* Full SteamInput support
* Can use more specialized proton versions
* Familiar to those with a Steam Deck - options like EmuDeck make setup fairly easy. 
* Easier battery management (I get better battery life)

**Cons**
* DS emulation has significantly less features
* Charge limit and power passthrough under 100% both are not yet available.
* Configuration and setup is better done with a keyboard in desktop mode
* Android-specific ports aren't very usable (Lepton is still in its infancy)
* Less mature on-screen keyboard options
* Desktop emulators are more of a pain to configure on the fly.
* Requires a lot of setup for additional utility
* No flashy Android launchers
* Less community support / dev work (you'll want to be in the Armada discord)
* Newer. Stable branch leaves you out of vast improvements and preview branch may be a bit buggy with new features

You can find documentation on installing ArmadaOS here: https://armadaos.dev/getting-started/flashing-to-an-sd-card/

## General Tips

Armada Control contains a large amount of options that will be relevant. In general, attempting to get the FEX fast preset working is generally the best way to directly improve performance. I have the fast preset on by default when new games are installed. In general, the bottleneck for most games is GPU - setting a medium or large underclock on the CPU will give you much more consistent performance, as well as improved thermals and battery life. For simulation games or MMORPGs, you generally want a small or no underclock.

At time of writing, the power control in the second tab does not work, use the one underneath the performance overlay to actually switch power profiles.

You can turn on the bottom screen in GameMode via the settings in Armada Control with the far right menu. This is also where brightness for the bottom screen can be changed.

I would not recommend using Plasma Mobile for desktop mode as the task switcher does not work on dual screen.

Plasma Mobile tends to need some configuration before it's usable.

### Decky

Decky is the last icon on the Quick Access Menu that looks like a plug, where Armada Control and Store are. It can be expanded beyond these two things.

Decky has an enormous plugin ecosystem with a lot of very wonderful features. Some useful plugins:
* Tailscale and Syncthing for easy management of either. (Tailscale comes preinstalled on Armada)
* SteamGridDB for managing non-steam game artwork
* CSS Loader for customizing visuals
* Decky Clipboard for getting you passwords in GameMode
* Various music management options (I use Museck for my Navidrome server)
* Pause Games for the ability to halt games even when they do not have a pause feature
* Volume Mixer for adjusting volume per-program

You can install the majority of these plugins from the Plugin Store included in Decky.


## Customization and Setup

Armada comes ready-to-use out of the box for steam games specifically, but presuming you'll want both emulated games and some utility features, read on.

### Software

Armada includes two ways to install software: the Armada Store and Bazaar. The Armada Store contains every emulator you could want (excluding Eden) and some additional utility software. Bazaar is a general flatpak installer, where you can install things like Syncthing, Vesktop, Angelfish, etc.

It is generally recommended to install software from the armada store if it exists there instead of installing it from Bazaar, as some software includes modifications for dual screen or Armada specifically.

### Discord

You can launch Discord on the bottom screen for general chatting by using the "bottom screen" toggle in the Armada Control decky plugin and launching Vesktop/Webcord.

For streaming in game mode - make sure you have Vesktop installed as a non-steam game. You just need to set the environment variable `ENABLE_GAMESCOPE_WSI` to `0` - you can do this by either putting `ENABLE_GAMESCOPE_WSI=0` in your launch commands, or you can set a global environment variable to automatically apply it to anything you run in Armada Control.
In the default profile, scroll down to environment tap "add custom variable." The variable is `ENABLE_GAMESCOPE_WSI` and value is `0`.
From there, just launch Vesktop as a non-steam game. When you join the call, you should be able to select the game screen. You may need to refresh the audio sources to get the game's audio to pop up in the list. 

### Emulation

MelonDS requires a bit of massaging to be comfortable. All of the settings do work, however you will likely want to set a controller hotkey for fullscreen. At time of writing, save states, shaders, and swapping screens have not been implemented.

For the remaining emulators, setup is identical to the Steam Deck.

#### Getting games into GameMode
If you're a fan of EmuDeck, it has an Armada release: https://www.patreon.com/dragoonDorise/posts/armadaos-here-we-170880729

Alternatively, the Armada Store has a software called "Steam Rom Manager" which allows you to add your roms to GameMode in bulk. The roms will then show up per system in the "Collections" tab, complete with art.

You will need to set up Steam Rom Manager via Desktop mode. A "parser" is needed per system, and SRM comes with an abundance of pre-set parsers that allow you to automatically have the options selected for you, if you just pick the game folder. You can find more information here: https://steamgriddb.github.io/steam-rom-manager/

For anything installed by the Armada Store, the executables will be in "~/Applications/"

#### Eden
Eden Stable for ARM Linux does not currently launch games - you will need to use the PGO version of Eden Nightly, which can be found here: https://git.eden-emu.dev/eden-ci/nightly/releases

### Android *Stuff*

#### Speaker Fix
You may be familiar with the JamesDSP eq preset that is popular among Thor owners - installed by software like OTPTweaks and ThorTune. A community member has created an automated installer that both applies the preset and keeps it "hands off" - meaning if you're not using the speakers, you no longer need to toggle JamesDSP off manually. That fix can be applied by running the install command listed on this page: https://github.com/winghugs/thor-armada-audio-fix

Note that this can cause some frequencies to peak the speakers slightly.

#### Android-Specific Dual Screen Ports
While it would be best to encourage the devs of these projects to compile for Linux as well as Android, some dual screen Android ports work via Valve's Lepton and Virtudude's dual screen version of it. At the time of writing, this is only available in the preview branch, and you can add dual screen ports by simply using the Armada Store's "Add a non-steam game" and selecting the downloaded APK.

Ports that are currently working include Project Picori/Minish Cap, and Dusklight DS - many are untested and you can give them a shot. More will likely be available as Lepton improves.

#### Waydroid
Waydroid is a virtualized Android environment that allows you to install various Android apps via APKs or the Google App Store (or FDroid or Aurora Store / etc)

Setup is pretty trivial - just launch Waydroid in desktop mode, enter the following URLs and let it install:

System OTA: https://ota.waydro.id/system
Vendor OTA: https://ota.waydro.id/vendor

*It is heavily recommended to use the Google Apps version of Waydroid unless you know what you're doing, many apps require those services.* Reinstalling Waydroid after it's initialized is a pain.

You can launch Waydroid from Plasma Mobile when using the bottom screen in GameMode, if you prefer to just have an Android environment on the bottom screen.

#### Emulation

I have not had good luck with emulation via Lepton, though Waydroid tends to work okay. It is generally recommended to use the Linux builds rather than running it through an Android layer.