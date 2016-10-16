## ![3D Ultra MiniGolf icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUMG.png) [3·D Ultra MiniGolf](http://sierrachest.com/index.php?a=g&id=108&fld=s)

### Game Install

- :white_check_mark: Copy the `MINIGOLF` folder from the CD to your hard drive.
- :small_blue_diamond: _Very optional._  Download and run Sierra's v1.1 update ([[below|3D Ultra MiniGolf Series#sierra-updates]]) from any folder.
  - This adds the network play feature but I also lost background music.
- :large_blue_diamond: _Optional._  MiniGolf v1.1 on Windows 10.  Install DirectPlay for network gaming:
  - Hit the Windows key
  - Start typing "Turn Windows features on or off" and select it when the Start menu finds it
    - [x] Legacy Components
      - [x] DirectPlay
- :large_blue_diamond: _Optional._  Set the compatibility mode for `MINIGOLF.EXE` to:
  - [x] Run in 640 x 480 screen resolution
- :white_check_mark: Download and run the RBXIT Win7 Patch ([[below|3D Ultra MiniGolf Series#rbxit-win7-patches]]) from your `MINIGOLF` folder.

### Sierra Updates

:large_blue_diamond: : v1.0 to v1.1: [The Sierra Help Pages - 3-D Ultra Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/3-DUltraSeriesUpdates.html)

### RBXIT Win7 Patches

:white_check_mark: v1.0 and v1.1: [3DUltraMiniGolf-10-11-Win7fix.r2.exe](https://github.com/juanitogan/rbxit/releases/download/all.r1/3DUltraMiniGolf-10-11-Win7fix.r2.exe)

### Outstanding Issues

- Very few GFX on the Preferences screen work.  Same on various other UI screens.  More of a Sierra issue than a Windows issue, I believe.
- Mouse clicks can carry past one screen and into the next, probably due to fast processors these days and poor event handling.  Thus, the intro screens to the holes are often not seen and the voice overs for them get piled up on the putter announcement voice overs.  More of a Sierra issue than a Windows issue, I believe.
- v1.1: No music.  ???  Pretty strange this gets broken with the v1.1 update.  (Although, with v1.0 it appears if you rename the `MINIGOLF` folder or place it under a path with spaces in it, you will lose music as well.  Possibly related but a quick browse through the EXE didn't reveal any path problems.)
- v1.1: If you lose the game screens while attempting to set up networking, hit Alt+Tab to bring hidden dialogs back to the front to regain control.
- Other issues same as listed for MiniGolf Deluxe below.  Get a copy of Deluxe if you can.  It cleans up the above issues.

----

## ![3D Ultra MiniGolf Deluxe icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUMGD.png) [3·D Ultra MiniGolf Deluxe](http://sierrachest.com/index.php?a=g&id=249&fld=s)

a.k.a. _Family Fun 3D Minigolf deLuxe_

### Game Install

- :white_check_mark: Copy the `MiniGolf` folder from the CD to your hard drive.
  - :warning: European copies include too many files in too many places when you do this.  Therefore, delete these files from your `Minigolf` folder after copying:
    - `*.rbx` (actually, it is just `main.rbx` -- the patcher patches `DATA\main.rbx`, not this copy)
    - `*.mid`
    - `*.tap` _(the American copies don't have tape files ???)_
- :large_blue_diamond: _Optional._ :+1:  Copy the `mp3play.exe` program from the CD root to your `MiniGolf` folder if you want to hear the MP3 background music instead of the MIDI background music.  (Same music but better rendered.)
  - :information_source: European copies already have this in the right place.  Remove it if you don't want it.
- :large_blue_diamond: _Optional._  Windows 10.  Install DirectPlay for network gaming:
  - Hit the Windows key
  - Start typing "Turn Windows features on or off" and select it when the Start menu finds it
    - [x] Legacy Components
      - [x] DirectPlay
- :large_blue_diamond: _Optional._  Set the compatibility mode for `minigolf.exe` to:
  - [x] Run in 640 x 480 screen resolution
- :white_check_mark: Download and run the RBXIT Win7 Patch (below) from your `MiniGolf` folder.

### RBXIT Win7 Patches

:white_check_mark: v2.0 **(USA and Europe copies)**: [3DUltraMiniGolfDeluxe-20-Win7fix.r3.exe](https://github.com/juanitogan/rbxit/releases/download/3dumgd.patch.r3/3DUltraMiniGolfDeluxe-20-Win7fix.r3.exe)

### Outstanding Issues

- The videos on the help menu don't play from the menu.  You can find the AVI files in the DATA folder.
- The help program may not load.  [See info on Windows Help](https://github.com/juanitogan/rbxit#other-things-for-beating-games-into-shape).
- MIDI music does not respond to the music volume settings.  If your audio driver has a volume slider for FM Synth then you can control MIDI volume that way (this is becoming less common).  For other options [see info on MIDIVOL](https://github.com/juanitogan/rbxit#other-things-for-beating-games-into-shape).
- MP3 music is loud and does not quiet much with the volume settings.  Volume for an MP3 file can be changed without rewriting the audio data.  [See info on MP3Gain](https://github.com/juanitogan/rbxit#other-things-for-beating-games-into-shape).  (I dropped my MiniGolf MP3 files by 6dB across the set.  These files are unusually loud for today's codecs.)

### Acknowledgments

Thank you to Max for helping to get the European copies included in this patch.

----

## ![3D Ultra MiniGolf Deluxe Demo icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.3DUMG.png) 3·D Ultra MiniGolf Deluxe Demo

### Install Game

- :white_check_mark: We have the whole thing here already unpacked (not easy to do) and patched:
    - :point_right: [3DUltraMiniGolfDeluxeDemo-complete-Win7fixed.zip](https://github.com/juanitogan/rbxit/releases/download/1.0.0.3d-ultra-minigolf-deluxe-demo.0/3DUltraMiniGolfDeluxeDemo-complete-Win7fixed.zip)
- :white_check_mark: Unzip it on your hard drive and play.

:small_blue_diamond: We have the original installer here if you really really want it: [3DUltraMiniGolfDeluxeDemo-original-installer.zip](https://github.com/juanitogan/rbxit/releases/download/1.0.0.3d-ultra-minigolf-deluxe-demo.0/3DUltraMiniGolfDeluxeDemo-original-installer.zip)