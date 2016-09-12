### ![MissionForce: CyberStorm icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.CyberStorm.png) [MissionForce: CyberStorm](https://en.wikipedia.org/wiki/MissionForce:_CyberStorm) (CyberStorm 1)

> "Using Stem-gland, you can increase your Bioderm's performance in battle, at the risk of making him genetically unstable."

#### Game Install

**NOTE:** This game must run under a user with _admin privileges_ for the save and load fixes to work without crashing the game (ask Microsoft why only admins can enable compatibility settings).  Accounts on most personal computers are admin accounts.  You should be fine.  Accounts on most work computers, however, are not.  "Standard users" can still play single and multi-player games without save and load (network games are not savable in CyberStorm anyway).  I hope to find a solution for standard users some day but I doubt there will be enough demand for it to bother with it too much.

**NOTE ALSO:** This does not mean you should go into the compatibility tab for CSTORM.exe and change it to "Run this program as an administrator."  **You mess with the settings in the compatibility tab at your own risk of causing this patch to fail.**  Especially, if you play with "Change settings for all users."  If you've already gone down this road, follow this mantra and you _might_ recover: clean, reboot, clean again, reboot.

- :white_check_mark: Copy the `CSTORM` folder from the CD to your hard drive.
- :large_blue_diamond: _Optional._ :+1:  If you want to play networked games, copy the DirectPlay DLLs to the 32-bit system folder for your system (if there are not ones there already).  From your CD's `DIRECTX` folder copy `DPLAY.DLL, DPSERIAL.DLL, DPWSOCK.DLL` to:
  - 32-bit Windows: `\Windows\System32\`
  - 64-bit Windows: `\Windows\SysWOW64\` (System32 = 64-bit files, SysWOW64 = 32-bit files)
  - Not yet sure if you also need to turn on Windows Features >> Legacy Components >> DirectPlay (as that seems to install the `dp*x.dll` files which don't work for this game).
- :large_blue_diamond: _Optional._  Download and run Sierra's CSTORM11 update (from any folder).  (Optional because some players are not a fan of the game changes in this update.)
- :white_check_mark: Download and run the RBXIT Win7 Patch from your `CSTORM` folder.
- :warning: **Note to Windows 7 users:** It has become apparent that not all of the compatibility settings installed by this patch are effective in Windows 7 (and probably Windows Vista as well).  Until I can find the cause and fix for this, the current workaround is to still install the patch but to also launch the game with [DxWnd](https://sourceforge.net/projects/dxwnd/).  **This workaround appears to only be working for 64-bit Windows 7 and not 32-bit Windows 7.**  My apologies for this inconvenience and I hope to correct this once I get a working Windows 7 test setup.  The minimum DxWnd settings needed to run CS with good color are still being debated but give these a try (from default):
  - Main >> Name: CyberStorm
  - Main >> Path: \<your path to CSTORM.exe\>
  - To fix the mouse-alignment issue, try one of:
    - Main >> Generic >> uncheck: [_] Run in Window
    - Input >> Cursor handling >> uncheck: [_] Correct mouse position
  - To fix the color and/or video issues:
    - Video >> Initial virtual color setting >> try: 8 BPP, or 16 BPP, or ??? something else on this tab
- :small_blue_diamond: _Very optional._  After making sure the patch is working, set the compatibility mode for `CSTORM.EXE` to:
  - [x] Run in 640 x 480 screen resolution
  - But, why do this when CyberStorm can take advantage of most larger screen sizes to draw the in-game play field larger?  Even full 1080p at 1920&nbsp;x&nbsp;1080! :+1:  (Well, it can't do 1366&nbsp;x&nbsp;768 for some reason :-1: the size of a standard wide-screen monitor.  Yet, it _can_ do 136**0**&nbsp;x&nbsp;768 [see next bullet].)  To take advantage of larger screens, set the in-game preferences to one of these two options (requires game restart):
    - Run in windowed mode and maximize the window before launching a mission (risky because only certain window sizes will render correctly):
      - [ ] Game always fills entire screen
        - [x] _Use extra screen real-estate for battle terrain_
    - Run in full-screen mode:
      - [x] Game always fills entire screen
        - [x] Use extra screen real-estate for battle terrain
  - To automatically work around the 1366x768 caveat [[see this|Display resolution shortcuts]].  (The latest Win7 Patches include `SetRes.ps1` and `CSTORM-1360x768.bat` for your convenience to use and/or modify.)

#### Sierra Updates

:large_blue_diamond: v1.0 to v1.1: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html)

#### RBXIT Win7 Patches

:white_check_mark: v1.0 and v1.1 **(USA copies)**: [CyberStorm-10-11-Win7fix.r4.exe](https://github.com/juanitogan/rbxit/releases/download/all.r1/CyberStorm-10-11-Win7fix.r4.exe)

:white_check_mark: v1.0 and v1.1 **(Europe copies)**: [CyberStorm-10-11-Win7fix.r4.eu.exe](https://github.com/juanitogan/rbxit/releases/download/all.r1/CyberStorm-10-11-Win7fix.r4.eu.exe)

#### Homebrew Mods

:question::question::question: v1.2: There was a mod known as "V1.2" that appeared on [The Junkyard](http://forums.the-junkyard.net/showthread.php/8480-Cyberstorm-Single-Player-V1.2-%28Now-it-actually-works!%29) forums.  If you have it, please contact me so that I may host it possibly.

#### Outstanding Issues

- :grey_question: While save and load will now work for most of us on our personal machines, for some reason the Windows Compatibility workaround requires admin privs.  Thus, installing at the office in a "standard user" account will likely not work for saving and loading games.  If you are a "standard user" and will always have an admin nearby to enter their password then, of course, set the game to run as an admin and you'll be fine.
- Save and load do not appear to be working on Windows 7 (some or all versions?) without the DxWnd workaround.  This appears to be related to a report that `DisableUserCallbackException` is not effective on Windows 7 (even though the flag dates back that far).  More investigation is needed when time and resources permit.
- The help program is 16-bit and will not run on modern Windows.  It is Microsoft Multimedia Viewer and the content is in an MVB file (Multimedia Viewer Book).  There are several files in the `CSTORM\DOC` folder and you can try looking online for additional help.  Try [SierraGamers](http://www.sierragamers.com/aspx/m/660608), [The Sierra Chest](http://sierrachest.com/index.php?a=g&fld=s&id=335), or [The Sierra Help Pages](http://www.sierrahelp.com/Documents/Manuals.html).  [I have tested and plan on printing the whole thing out on XP to a PDF but I don't know if such a thing would qualify as a legal patch.]

##### Acknowledgments

Thank you to Carel de Bruin for helping to get the Europe patch built and tested.

Thank you to Hybrid for finding the DxWnd workaround for Windows 7.

Thank you to Khell for reporting my 32-bit mistake and testing the fix.

----

### MissionForce: CyberStorm - Troubleshooting

:point_right::point_right::point_right: Please use the [Issues](https://github.com/juanitogan/rbxit/issues) feature on GitHub (findable at the top of this page) for reporting issues.  It should work much better here than trying to converse on my Wordpress blog or YouTube.

Also, please report Windows version and 32 or 64 bit.  Copying in any error text from the DOS install window would also be helpful.

#### First, The Obvious

The patch must run from the same folder as CSTORM.EXE.  If you aren't technical enough to understand this then please find someone near you to help you.

#### Second, Did the patch finish successfully?

Many people ignore the messages in the DOS patch window and simply complain that the game isn't working without any further detail.  Don't be one of these people.

This is what patch failure looks like:

![Patch error screenshot](https://github.com/juanitogan/rbxit/blob/master/wiki-images/CSTORM.PatchError.png)

This is what patch success looks like:

![Patch success screenshot](https://github.com/juanitogan/rbxit/blob/master/wiki-images/CSTORM.PatchSuccess.png)

If you read the bottom few lines of the DOS window, it's usually not hard to tell if it completed successfully or not.  Note, however, that I did not take time to build too much smarts into the installer, so if you run it successfully once, it will fail each time after that unless you have recopied the RBX files from the CD.  This is normal.

Below are the three exit error messages created by the patch's script.  What needs to be reported, however, are the messages before these -- that is, report the messages output by the tools that triggered the error.

    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    !!! Error during audio file patching                      !!!
    !!! Maybe already patched, wrong region, or unknown print !!!
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Regarding the above message, see the _Random Crashing After Start_ section below for more details on file specs and why or why not you may be getting this message.  It could be any of the reasons the message indicates.  The most common is that you have run the patch a second time when you didn't need to and the files are already patched.  This message is typically preceded with a message like this:

    xdelta3: source C:\Games\Sierra\CSTORM\CYBDATA2.RBX source size 20.1 MiB [21107994] blksize 64.0 MiB window 64.0 MiB
    xdelta3: 0: in 941 B: out 8.00 MiB: total in 941 B: out 8.00 MiB: 347 ms
    xdelta3: target window checksum mismatch: XD3_INVALID_INPUT
    xdelta3: normally this indicates that the source file is incorrect
    xdelta3: please verify the source file with sha1sum or equivalent

Other causes are not choosing the right patcher (USA vs Europe) or, possibly, you have another unknown print.  If other prints are indeed found, I will hopefully work up a universal patcher.

    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    !!! Error during file copying !!!
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Regarding the above message, it is doubtful anyone will ever see this one.  If you do, check permissions on the CSTORM folder and such things.  This means at least one of the 5 files the patch adds to CSTORM (listed in _Random Crashing After Start_) failed to copy into the CSTORM folder from the temp SFX location.

    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    !!! Error during compatibility database install   !!!
    !!! Please report any message seen above          !!!
    !!! Perhaps sdbinst.exe does not exist on this OS !!!
    !!!   or it was blocked from executing            !!!
    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Regarding the above message, I don't have much to say yet on what may cause such an error other than what it already says.  Unlikely it will be seen.

#### Save/Load Still Crashing After Patching

The most common [and understandable] situation here relates to one of the notes at the top of the Game Install instructions.  If you have messed with the compatibility settings for CSTORM.EXE before applying this patch, you _may_ be in for a world of hurt.  In the ideal world, this should not be a problem, just turn them back off and you should be good to go.  I have, however, experienced inexplicable behavior on occasion where turning these settings back off does not return CSTORM.EXE to default behavior.  I have also heard reports of this from others.  Yet, if you persist with the mantra mentioned above "clean, reboot, clean again, reboot" you _should_ recover.  If you also toyed with the "Change settings for all users" button, clean those setting out as well if you can -- that is, clean with the same button.  Some have given up and are never heard from again (one person decided his machine was too powerful :no_mouth:... whatever).  Those who persist have succeeded (unless you're on Windows 7, then that's another story as noted above under both Game Install and Outstanding Issues).

Also, try removing that troublesome copy of CSTORM after reverting your compatibility settings and try fresh in a new path.  There is some logic to this with how the Windows Registry works, but it's also a long shot.

To be clear, this is what my Compatibility tab looks like for CSTORM.EXE and running the game on 64-bit Windows 10 with the patch (not a thing set):

![CSTORM.EXE Properties Compatibility tab](https://github.com/juanitogan/rbxit/blob/master/wiki-images/CSTORM.CompatibilityTab.png)

If you still want to poke at things, running this will undo what the patch does to fix save and load:

    CSTORM-Compatibility-Unset.bat

Conversely, running this will redo this part of the patch (without needing to redo the audio patch on the RBX files):

    CSTORM-Compatibility-Set.bat

:boom: My latest recovery ***theory*** for correcting from compatibility issues after a successful patch install:

1. Run `CSTORM-Compatibility-Unset.bat`
2. Clean out the compatibility tab settings
3. Reboot
4. Make sure the compatibility tab settings are still clean, otherwise, goto step 2
5. Run `CSTORM-Compatibility-Set.bat`
6. Run `CSTORM.EXE` and good luck!

##### Save/Load Still Crashing on Windows 7

As mentioned earlier, Windows 7 is still an outstanding case to fix.  In theory, the patch contains settings that are valid back to Windows 7 and, possibly, Windows Vista.  Yet, in practice, this theory seems to have failed.  I am working on acquiring a Windows 7 test machine to explore this issue.  In the meantime, 64-bit Windows 7 has the DxWnd workaround described in Game Install.  32-bit Windows 7 is still out of luck.  (Audio crashing should be fixed on all Windows versions.)

#### Random Crashing After Start

All crashing after game start that I have seen -- either right away after the intro AVI, or later in the menus or in a game -- are due to an audio-decoder bug.  This was the first fix I made and this is why some of the RBX files are patched.  I simply re-encoded the audio to the more stable (but bulkier) format.

Please be aware that some machines are **much** more prone to this crash than others.  Yet, even on a seemingly stable machine, without this patch, I can get it to crash on this bug if I poke it long enough.  Thus, always use this audio fix -- even if you think you don't need it.  In the grand scheme of things, this is an extremely stable mod.

Before the patch runs, these are the relevant file specs (file size and not "size on disk"):

    USA copies
    ------------------------------------------------------
    CYBDATA2.RBX,  15,306,390 bytes, 6/12/1996 12:05:46 PM
    CYBDATA3.RBX,  16,805,969 bytes, 6/12/1996 12:07:12 PM
    CYBDATA4.RBX, 165,223,668 bytes, 6/12/1996 12:32:16 PM

    Europe copies (same content, packed in a different order)
    ------------------------------------------------------
    CYBDATA2.RBX,  15,306,390 bytes, 8/28/1996 ‏‎8:38:52 AM
    CYBDATA3.RBX,  16,805,969 bytes, 8/28/1996 ‏‎8:40:12 AM
    CYBDATA4.RBX, 165,223,668 bytes, 8/28/1996 ‏‎8:55:06 AM

(Times are in EST [UTC-5:00], adjust for your time zone.)

After the patch, they should now be:

    USA and Europe copies
    ------------------------------------------------------
    CYBDATA2.rbx,  21,107,994 bytes, <patch run date>
    CYBDATA3.rbx,  35,168,363 bytes, <patch run date>
    CYBDATA4.rbx, 171,410,526 bytes, <patch run date>

Report any differences (there are rumors of something beside these known USA and Europe copies).  Report also, if you see any CYBDATA*.WIN7FIX files left behind.

If the above RBX files appear to be correctly patched and you are still experiencing crashing, report it.

The patch also adds these files to the CSTORM folder:

    CSTORM-1360x768.bat
    CSTORM-Compatibility-Set.bat
    CSTORM-Compatibility-Unset.bat
    CyberStorm1AppCompatibilityDB.sdb
    SetRes.ps1

If they are missing then the patch didn't finish for some reason.  Try again and copy and report any errors you see in the DOS window.

#### Maximizing the Game Screen

Unless you need 640x480 for personal reasons, if you aren't filling the screen like this...

![CyberStorm 1924x1084 screenshot](https://github.com/juanitogan/rbxit/blob/master/wiki-images/CSTORM.1924x1084.Screenshot.png)

... you are missing out.

Read the Game Install instructions again.

----

### ![CyberStorm 2: Corporate Wars icon](https://github.com/juanitogan/rbxit/blob/master/wiki-images/icon.CyberStorm2.png) [CyberStorm 2: Corporate Wars](https://en.wikipedia.org/wiki/CyberStorm_2:_Corporate_Wars)

_on the way ???_

Update: The 1.01 version from Sierra seems stable (1.0 runs animation and play too quickly) -- I may create a 32-bit patcher for it... and patch the audio anyway.  Not sure yet where to go with it.

#### Sierra Updates

v1.0 to v1.01: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html) (Appears to be a 16-bit patch program. Cannot run on a 64-bit OS.)
