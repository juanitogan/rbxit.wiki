Here's how to mount and unmount an image in the current folder from a command/batch file without loading anything extra onto Windows 7 and higher:
```
PowerShell Mount-DiskImage \"%CD%\image.iso\"
notepad
PowerShell Dismount-DiskImage \"%CD%\image.iso\"
```
Replace `image.iso` and `notepad` with whatever is needed (such as your game ISO and game EXE).  The path must be quoted in case of spaces in it and the quotes must be escaped with a backwack to be passed to PowerShell.

A stupidly simple tool for creating ISOs from discs or folders, by the way, is [ISO Creator](http://sourceforge.net/projects/iso-creator-cs/).  (Although, the UI is a little backwards with the destination file appearing up top and the source selectable below that.)