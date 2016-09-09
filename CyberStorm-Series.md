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
- :small_blue_diamond: _Very optional._  Set the compatibility mode for `CSTORM.EXE` to:
  - [x] Run in 640 x 480 screen resolution
  - But, why do this when CyberStorm can take advantage of most larger screen sizes to draw the in-game play field larger?  Even full 1080p at 1920&nbsp;x&nbsp;1080! :+1:  (Well, it can't do 1366&nbsp;x&nbsp;768 for some reason :-1: the size of a standard wide-screen monitor.  Yet, it _can_ do 136**0**&nbsp;x&nbsp;768 [see next bullet].)  To take advantage of larger screens:
    - Run in windowed mode and maximize the window before launching a mission, or
    - Run in full-screen mode with the following in-game preference set (requires game restart):
      - [x] Use extra screen real-estate for battle terrain
  - To automatically work around the 1366x768 caveat [[see this|Display resolution shortcuts]].  (The latest Win7 Patches include `SetRes.ps1` and `CSTORM-1360x768.bat` for your convenience to use and/or modify.)
- :white_check_mark: Download and run the RBXIT Win7 Patch from your `CSTORM` folder.
- :warning: Note to 64-bit Windows 7 users: It has become apparent that not all of the compatibility settings installed by this patch are effective in Windows 7 (and probably Windows Vista as well).  Until I can find the cause and fix for this, the current workaround is to still install the patch but to also launch the game with [DxWnd](https://sourceforge.net/projects/dxwnd/).  My apologies for this inconvenience and I hope to correct this once I get a working Windows 7 test laptop (donations accepted).  The minimum DxWnd settings needed to run CS with good color are still being debated but give these a try (from default):
  - Main >> Name: CyberStorm
  - Main >> Path: \<your path to CSTORM.exe\>
  - To fix the mouse-alignment issue, try one of:
    - Main >> Generic >> uncheck: [_] Run in Window
    - Input >> Cursor handling >> uncheck: [_] Correct mouse position
  - To fix the color and/or video issues:
    - Video >> Initial virtual color setting >> try: 8 BPP, or 16 BPP, or ??? something else on this tab

#### Sierra Updates

:large_blue_diamond: v1.0 to v1.1: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html)

#### RBXIT Win7 Patches

:white_check_mark: v1.0 and v1.1 **(USA copies)**: [CyberStorm-10-11-Win7fix.r3.exe](https://github.com/juanitogan/rbxit/releases/download/1.0.0.cyberstorm-10-11.r3/CyberStorm-10-11-Win7fix.r3.exe)

:white_check_mark: v1.0 and v1.1 **(Europe copies)**: [CyberStorm-10-11-Win7fix.r3.eu.exe](https://github.com/juanitogan/rbxit/releases/download/1.0.0.cyberstorm-10-11.r3.eu/CyberStorm-10-11-Win7fix.r3.eu.exe)

#### Homebrew Mods

:question::question::question: v1.2: There was a mod known as "V1.2" that appeared on [The Junkyard](http://forums.the-junkyard.net/showthread.php/8480-Cyberstorm-Single-Player-V1.2-%28Now-it-actually-works!%29) forums.  If you have it, please contact me so that I may host it possibly.

#### Outstanding Issues

- :grey_question: While save and load will now work for most of us on our personal machines, for some reason the Windows Compatibility workaround requires admin privs.  Thus, installing at the office in a "standard user" account will likely not work for saving and loading games.  If you are a "standard user" and will always have an admin nearby to enter their password then, of course, set the game to run as an admin and you'll be fine.
- Save and load do not appear to be working on Windows 7 (some or all versions?) without the DxWnd workaround.  This appears to be related to a report that `DisableUserCallbackException` is not effective on Windows 7 (even though the flag dates back that far).  More investigation is needed when time and resources permit.
- The help program is 16-bit and will not run on modern Windows.  It is Microsoft Multimedia Viewer and the content is in an MVB file (Multimedia Viewer Book).  There are several files in the `CSTORM\DOC` folder and you can try looking online for additional help.  Try [SierraGamers](http://www.sierragamers.com/aspx/m/660608), [The Sierra Chest](http://sierrachest.com/index.php?a=g&fld=s&id=335), or [The Sierra Help Pages](http://www.sierrahelp.com/Documents/Manuals.html).  [I have tested and plan on printing the whole thing out on XP to a PDF but I don't know if such a thing would qualify as a legal patch.]

##### Acknowledgments

Thank you to Carel de Bruin for helping to get the Europe patch built and tested.

Thank you to Hybrid for finding the DxWnd workaround for Windows 7.

----

### [CyberStorm 2: Corporate Wars](https://en.wikipedia.org/wiki/CyberStorm_2:_Corporate_Wars)

_on the way_

#### Sierra Updates

v1.0 to v1.0.1: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html) (Appears to be a 16-bit patch program. Cannot run on a 64-bit OS.)
