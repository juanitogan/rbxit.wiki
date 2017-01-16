## ![3D Ultra Pinball icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUPinball.png) [3·D Ultra Pinball](https://en.wikipedia.org/wiki/3-D_Ultra_Pinball) ([Outpost](https://en.wikipedia.org/wiki/Outpost_%28video_game%29))

### Game Install

- :white_check_mark: Copy the `UPINBALL` folder from the CD to your hard drive.
- :large_blue_diamond: _Optional._  If you want to see the intro and finale videos (instead of just hear them) you have a few options:
  - _(Easiest)_ Set the compatibility mode for `PINBALL.EXE` to:
    - [x] Run this program in compatibility mode for: `Windows 98` (or earlier)
      - But then you always get that UAC window, each time you launch, asking if you want to allow this app to make changes to your device.
  - _(My preference)_ Install a better Indeo 3 video codec than the Microsoft one, such as _ffdshow_:
    - Follow this guide: [[Indeo Video codec install]] ... but enable Indeo 3 with _ffdshow_ instead of (or in addition to) Indeo 5.
  - _(An odd solution)_ Re-encode to another VFW-compatible format that works better such as Cinepak (at a small loss in quality and a slight color shift).  Cinepak is pretty much the only viable option here that Microsoft includes a VFW codec for (MS Video 1 looks bad, and you probably won't find an encoder for MS RLE Video).  Hint: If you install _ffmpeg_ and add it to your path, the commands to re-encode the AVIs (copy the audio stream, don't re-encode it) would be:
    - `ffmpeg -i FINALE.AVI -vcodec cinepak -acodec copy FINALE.new.AVI`
    - `ffmpeg -i UPB.AVI -vcodec cinepak -acodec copy UPB.new.AVI`
    - Run these commands then rename the files as appropriate to replace the old with the new.
- :warning: This game's near-full-screen autosized window can be problematic on later Windows versions with the game failing to stay on top of the taskbar.  Your options with this game are:
  - Maximize the window and restart.  (This is what 99.999% of you want.)
  - Leave the window normalized and set the compatibility mode for `PINBALL.EXE` to:
    - [x] Run this program in compatibility mode for: `Windows 98` (or earlier)
    - But this is a pain for what you get.  There is no full-screen mode and this autosized window assumes a taskbar of a certain height along the bottom of the screen.  Thus, you might as well ignore this.  If you have the taskbar elsewhere, this will get the window on top of it but you will really get better results with the maximized option.

### RBXIT Win7 Patches

_(none needed)_ :+1:

### Outstanding Issues

- The background music (MIDI) gets stuck in really slooooow play at the start of the second table, _Mine_.  To work around it, keep music off or go to Preferences and toggle music off and back on.
- At program launch, a message box pops up with: ":warning: Running SETUP first, will ensure optimum performance of this demo."  Select OK and ignore it.  The game runs just fine and not in a demo mode as far as I can tell.  (This should be an easy one to solve.  Probably just looking for a file somewhere.)
- The help program is 16-bit and will not run on 64-bit era Windows.
- The credits scroll way too fast in the "About" screen.  The horror!:scream: 

----

## ![3D Ultra Pinball: Creep Night icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUPCreepNight.png) [3·D Ultra Pinball: Creep Night](https://en.wikipedia.org/wiki/3-D_Ultra_Pinball)

### Game Install

- :white_check_mark: There are two options for installing for play without the CD:
  - 1. (_Favorite_) Copy the `UPBALL2` folder from the CD to your hard drive.
    - Then, copy the `ENGLISH\HELP` folder from the CD to the `UPBALL2` folder on your hard drive so that you now have a `UPBALL2\HELP` folder (it does not need to be under an `ENGLISH` folder).
  - 2. (_Not my favorite_) Download and run this 3rd-party installer from any folder (Windows XP and later):
    - [The Sierra Help Pages - New Installers for Sierra Games](http://www.sierrahelp.com/Patches-Updates/NewSierraInstallers.html)
  - 3. Sierra's installer is 16-bit so this is not an option (it would be similar to _The Lost Continent_ instructions if it were).
- :large_blue_diamond: _Optional._  If you want to see the intro and finale videos (instead of just hear them) you have a few options:
  - _(Easiest)_ Set the compatibility mode for `PINBALL2.EXE` to:
    - [x] Run this program in compatibility mode for: `Windows XP (Service Pack 3)` (or earlier)
      - But then you always get that UAC window, each time you launch, asking if you want to allow this app to make changes to your device.
  - _(My preference)_ Install a better Indeo 3 video codec than the Microsoft one, such as _ffdshow_:
    - Follow this guide: [[Indeo Video codec install]] ... but enable Indeo 3 with _ffdshow_ instead of (or in addition to) Indeo 5.
  - _(An odd solution)_ Re-encode to another VFW-compatible format that works better such as Cinepak (at a small loss in quality and a slight color shift).  Cinepak is pretty much the only viable option here that Microsoft includes a VFW codec for (MS Video 1 looks bad, and you probably won't find an encoder for MS RLE Video).  Hint: If you install _ffmpeg_ and add it to your path, the commands to re-encode the AVIs (copy the audio stream, don't re-encode it) would be:
    - `ffmpeg -i FINAL1.AVI -vcodec cinepak -acodec copy FINAL1.new.AVI`
    - `ffmpeg -i FINAL2.AVI -vcodec cinepak -acodec copy FINAL2.new.AVI`
    - `ffmpeg -i INTRO1.AVI -vcodec cinepak -acodec copy INTRO1.new.AVI`
    - `ffmpeg -i INTRO2.AVI -vcodec cinepak -acodec copy INTRO2.new.AVI`
    - Run these commands then rename the files as appropriate to replace the old with the new.
- :large_blue_diamond: _Optional._ :+1:  Crank up the audio and visual settings (default turns these on but the 3rd-party installer defaults them off):
  - From in game: Main Menu >> Preferences >> Detail Level:
    - [x] Use Ambient Sounds and Animations
    - [x] Use 22 MHz Sounds
    - [x] Use Multiple Sounds
    - [x] Pre-load Animations
- :warning: Full-screen mode can be problematic on later Windows versions with the game failing to stay on top of the taskbar.  Your best options with this game are:
  - Run in window mode.
  - Run in window mode and maximize the window to get near-full-screen mode without glitches.
  - Run in full-screen mode and set your taskbar to autohide.  (Another PowerShell script?)
- :large_blue_diamond: _Optional._  If the help program does not load (and it likely will not on Window Vi and later) try using one of the `WinHlp32.exe` installers from Microsoft.  Attempting to open the help system in-game should take you to the appropriate MS page but, if it does not, [look here](https://support.microsoft.com/en-us/kb/917607).  Currently, `WinHelp32.exe` installers are available for Windows Vista through Windows 8.1.  Windows 10 appears out of luck so far.

### RBXIT Win7 Patches

_(none needed)_ :+1:

### Outstanding Issues

- The opening video plays at 320x240 instead of 640x480.  Switching the files around doesn't fix it.
- The "Main Menu >> Preferences >> Detail Level >> Use Digital Music" option gives the following message and I don't yet know what it is about:
  - :warning: Digital music is not available on your system.
- MIDI music does not respond to the music volume settings.  If your audio driver has a volume slider for FM Synth then you can control MIDI volume that way (this is becoming less common).  For other options [see info on MIDIVOL](https://github.com/juanitogan/rbxit#other-things-for-beating-games-into-shape).
- The game CD has 2 audio tracks in addition to the data track.  The two tracks appear to be identical except that the first has exactly 3 extra seconds of silence at the end.  Perhaps this was intended as background music instead of the MIDI files but I have my doubts since it is so short.  Anyhow, if you want some hints as to what to do with them, see this guide:
  - [[Playing background music tracks from Enhanced CDs]]
- The full-screen game window does not stay on top of taskbar with Windows 10 (as addressed under Game Install above).  Others?  This can cause slight alignment problems with dialog windows versus their frames.
- The "Windows >> Normal Window" menu item doesn't ever show as checked on some (any?) systems.
- No help system under Windows 10 (as addressed under Game Install above).

----

## ![3D Ultra Pinball: The Lost Continent icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUPTheLostContinent.png) [3·D Ultra Pinball: The Lost Continent](https://en.wikipedia.org/wiki/3-D_Ultra_Pinball)

### Game Install

- :white_check_mark: There are two options for installing for play without the CD:
  - 1. Copy the `UPBALL3` folder from the CD to your hard drive.
    - Crazy simple, huh?
  - 2. Run Sierra's installer on the CD:
    - Run `Autoplay.exe`.  Some hints:
      - Choose `Small Install` (or, whatever, actually).
      - `Clear All` demo installations.
      - `(x) DO NOT Install Bookmarks` (they won't do you any good anyway).
      - `No`, do not check for updates (there aren't any -- that message is based on date and is misleading).
      - `Register Later` (since it surely won't work).
    - Anyway... after installation, copy these files from the CD `UPBALL3` folder to your install folder:
      - `RESOURCE.001`
      - `RESOURCE.MAP`
      - `final1.avi` (you can skip this low-res one)
      - `final2.avi` (you can skip this if you don't want the videos)
      - `intro1.avi` (you can skip this low-res one)
      - `intro2.avi` (you can skip this if you don't want the videos)
    - With the fat `RESOURCE.001` in place, this file can now be removed:
      - `OVERRIDE.DAT`
- :information_source: The intro and finale videos are in Cinepak format and should play fine on all Windows versions to date.
- :information_source: The audio and visual settings are already defaulted at their highest:
  - From in game: Main Menu >> Preferences >> Detail Level:
    - [x] Use Ambient Sounds and Animations
    - [x] Use 22 MHz Sounds
    - [x] Use Multiple Sounds
    - [x] Pre-load Animations
- :warning: Full-screen mode can be problematic on later Windows versions with the game failing to stay on top of the taskbar.  Your best options with this game are:
  - Run in window mode.
  - Run in window mode and maximize the window to get near-full-screen mode without glitches.
    - Restart after first maximizing to fix the game screen stretch dimensions.
  - Run in full-screen mode and set your taskbar to autohide.  (Another PowerShell script?)
- :large_blue_diamond: _Optional._  If the help program does not load (and it likely will not on Window Vi and later) try using one of the `WinHlp32.exe` installers from Microsoft.  Attempting to open the help system in-game should take you to the appropriate MS page but, if it does not, [look here](https://support.microsoft.com/en-us/kb/917607).  Currently, `WinHelp32.exe` installers are available for Windows Vista through Windows 8.1.  Windows 10 appears out of luck so far.

### RBXIT Win7 Patches

_(none needed)_ :+1:

### Outstanding Issues

- The "Main Menu >> Preferences >> Detail Level >> Use Digital Music" option gives the following message and I don't yet know what it is about:
  - :warning: Digital music is not available on your system.
- MIDI music does not respond to the music volume settings.  If your audio driver has a volume slider for FM Synth then you can control MIDI volume that way (this is becoming less common).  For other options [see info on MIDIVOL](https://github.com/juanitogan/rbxit#other-things-for-beating-games-into-shape).
- The full-screen game window does not stay on top of taskbar with Windows 10 (as addressed under Game Install above).  Others?  This can cause slight alignment problems with dialog windows versus their frames.
- The "Windows >> Normal Window" menu item doesn't ever show as checked on some (any?) systems.
- No help system under Windows 10 (as addressed under Game Install above).

----

## ![3D Ultra Pinball: NASCAR icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUPNASCAR.png) [3·D Ultra Pinball: NASCAR®](https://en.wikipedia.org/wiki/3-D_Ultra_Pinball)

### Game Install

- :white_check_mark: There are two options for installing for play without the CD:
  - 1. Copy the `NASCAR Pinball` folder from the CD to your hard drive.
  - 2. Run Sierra's installer on the CD:
    - Run `Autorun.exe`.  Some hints:
      - Choose `Large Install`.
      - `Cancel` out of the Indeo 5 video codecs installation.  It is ineffective.
      - `(x) Do not install bookmarks` (they won't do you any good anyway).
      - `No`, do not check for updates (there aren't any -- that message is based on date and is misleading).
      - `Register Later` (since it surely won't work).
    - The large install is sufficient to play without the CD as long as you don't mind the loss of the videos.  More on this below.
- :large_blue_diamond: _Optional._  If you want to see the intro video and the Pinball Vault videos, you need to install an Indeo 5 video codec.
  - [[Indeo Video codec install]]
  - _(An odd solution)_ Alternatively, re-encode to another VFW-compatible format that works better such as Cinepak (at a small loss in quality and a slight color shift).  Cinepak is pretty much the only viable option here that Microsoft includes a VFW codec for (MS Video 1 looks bad, and you probably won't find an encoder for MS RLE Video).  Hint: If you install _ffmpeg_ and add it to your path, the commands to re-encode the AVIs (copy the audio stream, don't re-encode it) would be:
    - `ffmpeg -i intro.avi -vcodec cinepak -acodec copy intro.new.avi`
    - _etc._
    - Run these commands then rename the files as appropriate to replace the old with the new.
- :large_blue_diamond: _Optional._ :+1:  Enable video playback without the CD.
  - :warning: If you don't know how to edit the Windows Registry, don't do any of this.
  - If you used Sierra's installer, copy the `NASCAR Pinball\avi` folder from the CD to the install folder on your hard drive.
  - If you used Sierra's installer, the game's `CDPath` Windows Registry entry needs to be updated to the parent of the `avi` folder.  For example:
    - 32-bit Windows: `HKEY_LOCAL_MACHINE\SOFTWARE\Sierra On-Line\3D Ultra NASCAR Pinball\Settings`
    - 64-bit Windows: `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Sierra On-Line\3D Ultra NASCAR Pinball\Settings`
      - Set `CDPath` to `C:\Games\Sierra\NASCAR Pinball` (correct this for your path).
    - This setting is optional if you didn't use Sierra's installer as it seems to find the AVIs just fine without this registry entry.
    - More on this below.
- :large_blue_diamond: _Optional._ :+1:  Enable 16-bit audio and 16-bit graphics (slight improvements).
  - :warning: If you don't know how to edit the Windows Registry, don't do any of this.
  - See `NASCAR Pinball\data16\ThrillSeekers.txt` for more info.
  - Move (or copy) all the files from `NASCAR Pinball\data16` (hard drive or CD) to your `NASCAR Pinball\data` folder.
  - Add two new entries to the Windows Registry:
    - 32-bit Windows: `HKEY_LOCAL_MACHINE\SOFTWARE\Sierra On-Line\3D Ultra NASCAR Pinball\Settings`
    - 64-bit Windows: `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Sierra On-Line\3D Ultra NASCAR Pinball\Settings`
      - Add new String Value `Audio Depth` with a value of `16`.
      - Add new String Value `Bit Depth` with a value of `16`.
    - If you want to create your own .reg file (such as `Pinball.reg`) to set 16-bit as well as video path, it would contain these lines and blank lines (correct the `CDPath`):
      - `REGEDIT4`
      - &nbsp;
      - `[HKEY_LOCAL_MACHINE\SOFTWARE\Sierra On-Line\3D Ultra NASCAR Pinball\Settings]`
      - `"CDPath"="C:\\Games\\Sierra\\NASCAR Pinball"`
      - `"Audio Depth"="16"`
      - `"Bit Depth"="16"`
      - &nbsp;
    - Install it by running this from a command window in administrator mode:
      - `reg import "Pinball.reg" /reg:32`
    - If you want to click-install a .reg file on 64-bit Windows, you will likely need to change the key path in the file (this method is not guaranteed as some versions of Windows may force this to the 64-bit area instead of the 32-bit area of the registry):
      - `[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Sierra On-Line\3D Ultra NASCAR Pinball\Settings]`
- :small_blue_diamond: _Very optional._  Some dirt from the top menu can sometimes be seen in full-screen mode on Windows 10: a small rectangle of pixels on the upper right outside of the game screen.  Visible or not, this pushes the game window off the edge of the screen to the left and upward 4 pixels.  To get rid of this tiny glitch set the compatibility mode for `Pinball.exe` to:
  - [x] Run this program in compatibility mode for `Windows 8`
    - (Any pre-10 version will work to change the look and feel of the top menu.)

### RBXIT Win7 Patches

_(none needed)_ :+1:

### Outstanding Issues

- The game can crash when moving from fullscreen to windowed.  Try switching at different points such as a paused game.  Once it sticks, it stays.  A more radical workaround is to set this in the registry yourself.

----

## ![3D Ultra Pinball: Thrillride icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUPThrillride.png) [3·D Ultra Pinball: Thrillride](https://en.wikipedia.org/wiki/3-D_Ultra_Pinball)

### Game Install

- :white_check_mark: Presented are two options for installing and both require the CD (or CD ISO) to play:
  - 1. Copy the `Thrillride` folder from the CD to your hard drive.
    - You can delete the `*.avi` and `*.mov` files from `Thrillride\data` if you want.  The game looks for these files on the CD and will not check your hard drive.
  - 2. Run Sierra's installer on the CD:
    - Run `AutoPlay.exe`.  Some hints:
      - `No`, do not check for updates (it won't work).
      - `Register Later` (since it surely won't work).
      - The Indeo 5 video codecs installation still works.  All it seems to do is enable the dormant files on the system.  (It also adds an iyvu9_32.dll for some mixed-up reason.)  Consider this before agreeing to these codecs: [[Indeo Video codec install]].
        - If you do install these codecs, there is no need to reboot on modern systems like it will ask you to.  Codecs are enabled instantly these days.
- :information_source:  The CD must be in the drive to verify and play the game.  This is not a cracks project so I can't help you there.  Albeit, because this project is about running old games on new machines, and because some new machines don't have CD drives, if you have the CD and another machine with a CD drive, [this application](http://sourceforge.net/projects/iso-creator-cs/) should be able to help you create a mountable virtual CD to help your situation.
  - Then read [[Mount and unmount disk image on demand]].
    - For example, I have a file in my `Thrillride` folder called `PinballNoCD.cmd` with these lines:
      - `PowerShell Mount-DiskImage \"%CD%\Thrillride.iso\"`
      - `Pinball`
      - `PowerShell Dismount-DiskImage \"%CD%\Thrillride.iso\"`
  - Furthermore, the game merely looks for a disc with a `Thrillride` volume name.  Thus, you can minimize the ISO size by creating one with no content and that volume name (oops, I guess I sorta just cracked it).  I'll let you figure out how to do that (hint: an ISO does not need to be created from a disc).
    - If you also want the intro video and Hershey commercials, create an ISO with this file structure:
      - :open_file_folder: `Thrillride`
        - :open_file_folder: `data`
          - :movie_camera: `Hershey1.avi`, :movie_camera: `Hershey2.avi`, :movie_camera: `Intro.avi`
    - If you also want to re-encode these videos to avoid Indeo 5 altogether, here's a hint:
      - ~~`ffmpeg -i Intro.old.avi -vcodec h264 -acodec aac Intro.avi`~~
      - `ffmpeg -i Intro.old.avi -vcodec cinepak -acodec copy Intro.avi`
      - Cinepak is pretty much the only viable option here that Microsoft includes a VFW codec for (MS Video 1 looks bad, and you probably won't find an encoder for MS RLE Video).  This comes at a at a small loss in quality and a slight color shift.  (I don't bother with this and use _ffdshow_ for my codecs instead.)
- :large_blue_diamond: _Optional._  If you want to see the intro video and the Hershey commercials, you need to install an Indeo 5 video codec.
  - [[Indeo Video codec install]]
- :large_blue_diamond: _Optional._ :+1:  Download and run Sierra's v1.0.1 update ([[below|3D Ultra Pinball Series#sierra-updates]]) from any folder.
- :large_blue_diamond: _Optional._ :+1:  Turn on 16-bit audio.
  - From in game: Main Menu >> Preferences >> Advanced >> Sound Quality.
- :small_blue_diamond: _Very optional._  Turn on windowed mode (to get around errors when exiting the game).
  - From in game: Main Menu >> Preferences >> Display mode.
- :small_blue_diamond: _Very optional._  Some dirt from the top menu can sometimes be seen in full-screen mode on Windows 10: a small rectangle of pixels on the upper right outside of the game screen.  Visible or not, this pushes the game window off the edge of the screen to the left and upward 4 pixels.  To get rid of this tiny glitch set the compatibility mode for `Pinball.exe` to:
  - [x] Run this program in compatibility mode for `Windows 8`
    - (Any pre-10 version will work to change the look and feel of the top menu.)

### Sierra Updates

:white_check_mark: v1.0 to v1.0.1: [The Sierra Help Pages - 3-D Ultra Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/3-DUltraSeriesUpdates.html)

### RBXIT Win7 Patches

_(none needed)_ :+1:

### Outstanding Issues

- Two crash messages on Windows 10 (others?) when exiting from full-screen mode.  We're exiting.  Annoying, but not spending much time on trying to fix.  Run in windowed mode if you want to avoid these messages.
- If you select a menu item or button that takes you out of the game but leaves the game open (Thrillride Home/Thrillride Web Site, View ReadMe file, or HERSHEYPARK :registered: Home), it can be difficult to get back.  On Windows 10, try opening the _start menu_ and then selecting Thrillride from the _taskbar_ while the start menu is still open.
- Links to the Thrillride Home/Thrillride Web Site, of course, don't work.  The Hershey Park one does.
- After the 1.0.1 upgrade, the menu item and button to View ReadMe file will instead search your path for any readme.txt and open the first one it finds.  To fix this, rename `ReadMe101.txt` to `ReadMe.txt` in your `Thrillride` folder.
