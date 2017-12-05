### How to install Indeo 5

Indeo 5 has been included in Windows since XP SP2 but not enabled (nor updated) since Vista.  Enable at your own risk since it is rumored to be vulnerable to malicious videos.
- To enable, run the following from a command line **in Administrator mode** (you should get a popup window confirming it is enabled):
  - On 32-bit Windows run: `regsvr32 %SystemRoot%\system32\ir50_32.dll`
  - On 64-bit Windows run: `regsvr32 %SystemRoot%\SysWOW64\ir50_32.dll`
- To disable (which may error, but still disable):
  - On 32-bit Windows run: `regsvr32 /u %SystemRoot%\system32\ir50_32.dll`
  - On 64-bit Windows run: `regsvr32 /u %SystemRoot%\SysWOW64\ir50_32.dll`

#### Alternative solution

A more modern solution is to install _ffdshow_ (now called [_ffdshow tryouts_](http://ffdshow-tryout.sourceforge.net/)).  I have no idea, however, if this has the same vulnerabilities as the above Microsoft/Intel codecs.  This open-source codec collection (based on [_FFmpeg_](http://ffmpeg.org/)) comes with an intimidating interface:
- [Download](https://sourceforge.net/projects/ffdshow-tryout/files/latest/download?source=files) and run the ffdshow installer with the default settings
- Run the "VFW configuration" app
- Decoder tab >> Codecs item on left >> find Indeo 5 on right
- Change Indeo 5 from "disabled" to "libavcodec"
- Click Apply and/or OK

![ffdshow screenshot](https://github.com/juanitogan/rbxit/blob/master/wiki-images/ffdshow.VFW.Indeo5.png)

👉 Note that _ffdshow_ may not be called for a particular format if you have more than one codec installed for that same format.  One way to check this is: Decoder tab >> Output item on left >> Stream settings >> [x] Flip video vertically.

[InstalledCodec](http://www.nirsoft.net/utils/installed_codec.html) is also useful for figuring out what's what.  You'll want to run the 32-bit version in 32-bit mode because the registry looks different depending on bit mode.  The codecs marked as type "Driver - Video" are what [VFW](https://en.wikipedia.org/wiki/Video_for_Windows "Video for Windows") uses.