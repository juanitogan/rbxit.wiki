### :warning: [MissionForce: CyberStorm](https://en.wikipedia.org/wiki/MissionForce:_CyberStorm) (CyberStorm 1)

> #### PLEASE READ: This patch fixes the in-game issues only. It does not fix the load and save problem. It was released anyway in hopes to help things along.  _Also, it does work for single- and hotseat-multi-player games done in a day._  So there is that.

> ### :sparkles: All issues fixed!  New release on the way.  Stay tuned for updates.

#### Game Install

- :white_check_mark: Copy the `CSTORM` folder from the CD to your hard drive.
- :large_blue_diamond: _Optional._  Download (linked below) and run Sierra's CSTORM11 update (from any folder).  (A few are not a fan of the game changes in this update.)
- :white_check_mark: Set the compatibility mode for `CSTORM.EXE` to:
  - [x] Reduced color mode `8-bit (256) color`
    - If you forget to do this on XP, you might have to reboot to get it to work.
- :small_blue_diamond: _Very optional._  Set the compatibility mode for `CSTORM.EXE` to:
  - [x] Run in 640 x 480 screen resolution
  - But why do this when CyberStorm can take advantage of most larger screen sizes to draw the in-game play field larger (but not the menu screens)? :+1:  That is, all except 1366 x 768 for some reason (the size of a standard wide-screen monitor). :-1:  Yet, it can use 136**0** x 768.  Even full 1080p at 1920 x 1080!  To take advantage of this feature:
    - Run in windowed mode and maximize the window before launching a mission, or
    - Run in full-screen mode with the following in-game preference set (requires game restart):
      - [x] Use extra screen real-estate for battle terrain
  - To automatically work around the 1366x768 caveat [[see this|Screen resolution batch files]].
- :small_blue_diamond: _Very optional._  Set the compatibility mode for `CSTORM.EXE` to:
  - [x] Run this program in compatibility mode for `Windows 95` (more or less)
    - If you are getting a disk space message from the game on startup, then setting this will get rid of that message.  What this will also do, however, is cause Windows to always ask you if you want to allow the game to modify Windows (unless you know how to get around this).  So, basically, you exchange one message (that doesn't always appear, depending on the modulo math of your disk space) for another.
- :white_check_mark: Download (linked below) and run the RBXIT Win7 Patch from your `CSTORM` folder.

#### Sierra Updates

:large_blue_diamond: v1.0 to v1.1: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html)

#### RBXIT Win7 Patches

:warning: v1.0 and v1.1: [CyberStorm-10-11-Win7fix.r2.exe](https://github.com/juanitogan/rbxit/releases/download/1.0.0.cyberstorm-10-11.r2/CyberStorm-10-11-Win7fix.r2.exe) **(this link is disabled until new release is published)**

#### Outstanding Issues

- **FIXED: Please stand by!!!** :x: **The load and save functions crash the game immediately!  Argh!**  I am releasing this anyway in case this patch helps things along for figuring that next step out.
  - The game is compiled with Watcom C/C++ in case anyone has some decompiling skills and wants to help out.
  - Part of the problem is that the game quits without logging an error with Windows.  This makes it harder to track down.  By hacking up `CWARSDLL.DLL` I have been able to see that `CSTORM.EXE` calls `CWARSDLL.DLL` calls `comdlg32.dll`.  I do this by forcing CWARSDLL to call a local copy of comdlg32, which may then error or simply die, depending on the version.  The ones that error show comdlg32 to have the fault.  But I don't really know if the fault is in comdlg32 or one of its dependencies (being:
`ole32.dll
VERSION.dll
IMM32.dll
MPR.dll
WINSPOOL.DRV
UxTheme.dll
msvcrt.dll
ntdll.dll
SHLWAPI.dll
KERNEL32.dll
USER32.dll
GDI32.dll
ADVAPI32.dll
COMCTL32.dll
SHELL32.dll`).
  - I have noticed that `comctl32.dll` is suspiciously missing from the loaded DLLs when testing the above hack (along with a few firewall and network DLLs).  I should hack a copy of that in as well and see what happens.
  - I have also noticed on XP that these DLLs load and unload when opening and closing a file dialog:
`browseui.dll
cryptui.dll
iertutil.dll
normalize.dll
shdocvw.dll
urlmon.dll
wininet.dll
wldap32.dll`. 
Only two of those appear in the crash reports on Win10 (iertutil and urlmon) but those two are always loaded for this game on Win10 so I doubt that makes those two suspicious.
  - http://www.tenforums.com/general-discussion/21639-32-bit-common-dialogs-not-working-64-bit-os.html
  - http://owlnext.sourceforge.net/old/_kbase/00000007.htm
  - http://www.ceeke.be/blog/eac-crashes-on-open-file-dialog/
- FIXED! :x: Hotseat multiplayer games work as long as you don't select autosave (so no email games) but online multiplayer games fail when reaching the network page.
- The videos on the help menu don't play from the menu.  You can find the AVI files in the `CSTORM\DATA` folder.
- The help program is 16-bit and will not run on modern Windows.  It is Microsoft Multimedia Viewer and the content is in an MVB file (Multimedia Viewer Book).  There are several files in the `CSTORM\DOC` folder and you can try looking online for additional help.  Try [SierraGamers](http://www.sierragamers.com/aspx/m/660608), [The Sierra Chest](http://sierrachest.com/index.php?a=g&fld=s&id=335), or [The Sierra Help Pages](http://www.sierrahelp.com/Documents/Manuals.html).  [I have tested and plan on printing the whole thing out on XP to a PDF but I don't know if such a thing would qualify as a legal patch.]

----

### [CyberStorm 2: Corporate Wars](https://en.wikipedia.org/wiki/CyberStorm_2:_Corporate_Wars)

_on the way_

#### Sierra Updates

v2.0 to v2.1.0.1: [The Sierra Help Pages - Cyberstorm Series Updates](http://sierrahelp.com/Patches-Updates/Patches-Updates-Games/CyberstormSeriesUpdates.html)
