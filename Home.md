## Building on Windows

### Requirements

- [Visual Studio Community 2013](http://go.microsoft.com/fwlink/?LinkId=517284)

### Instructions

- Download [the master branch](https://github.com/jaruba/PowderPlayer/archive/master.zip) and unpack

- Open a command prompt in the same folder and do ``npm install``

- Download [NW.js v0.12.2 - Win 32bit](http://nwjs.io/), unpack it in the same folder

- Download [VLC 2.2.1 - Win 32bit (includes AVI file fix)](http://powder.media/vlc_2.2.1_win_ia32_with_avi_fix.zip), and unpack (the entire contents, including ``vlc.exe``) in ``node_modules/pw-wcjs-player/node_modules/wcjs-renderer/node_modules/webchimera.js/build/Release/`` (where ``WebChimera.js.node`` is)

- Run ``nw.exe``