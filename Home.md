# Building Powder Player

**!!!** Notes:

- cloning might take a very long time due to some very large files that have been recently removed from the repo

- in order to be able to use vlc instead of the internal player you will also need to add the vlc executable in the same folder with ``WebChimera.js.node``

## Windows

### Requirements

- [Visual Studio Community 2013](http://go.microsoft.com/fwlink/?LinkId=517284)

- [CMake](http://www.cmake.org/)

- [NW.js v0.12.2 - Win 32bit](http://dl.nwjs.io/v0.12.2/nwjs-v0.12.2-win-ia32.zip)

- [VLC 2.2.1 - Win 32bit (includes AVI file fix)](http://powder.media/vlc_2.2.1_win_ia32_with_avi_fix.zip)

### Instructions

- ``git clone --recursive https://github.com/jaruba/PowderPlayer.git``

- ``cd PowderPlayer``

- ``npm install``

- Optional: edit ``package.json`` and add ``--d3d9 --disable-d3d11`` to the chromium args. *On Windows the Player is not fully compatible with Direct3D 11*

- Unpack ``NW.js v0.12.2`` in the same folder

- Unpack ``VLC 2.2.1`` in ``node_modules/pw-wcjs-player/node_modules/wcjs-renderer/node_modules/webchimera.js/build/Release/`` (where ``WebChimera.js.node`` is)

- Run ``nw.exe``


***

## Mac OS X

### Requirements

- [Apple XCode](https://developer.apple.com/downloads/index.action)

- [CMake](http://www.cmake.org/)

- [NW.js v0.12.2 - OSX 64bit](http://dl.nwjs.io/v0.12.2/nwjs-v0.12.2-osx-x64.zip)

- [VLC 2.2.1 - OSX 64bit (includes AVI file fix)](https://github.com/RSATom/WebChimera.js/releases/download/v.0.1.3/libvlc_2.2.1_mac.zip)

### Instructions

- ``git clone --recursive https://github.com/jaruba/PowderPlayer.git``

- ``cd PowderPlayer``

- ``npm install``

- Unpack ``NW.js v0.12.2`` in the same folder

- Unpack ``VLC 2.2.1`` in ``node_modules/pw-wcjs-player/node_modules/wcjs-renderer/node_modules/WebChimera.js/build/Release/`` (where ``WebChimera.js.node`` is)

- Run ``nwjs``

***

## Linux

### Requirements

- for apt based distros: ``$ sudo apt-get install build-essential cmake libvlc-dev``

- [NW.js v0.12.2 - Linux 32bit](http://dl.nwjs.io/v0.12.2/nwjs-v0.12.2-linux-ia32.tar.gz)

- [VLC v2.2.1 - Linux 32bit](http://linux.softpedia.com/get/Multimedia/Video/VLC-2608.shtml)

### Instructions

- ``git clone --recursive https://github.com/jaruba/PowderPlayer.git``

- ``cd PowderPlayer``

- ``npm install``

- Unpack ``NW.js v0.12.2`` in the same folder

- Unpack ``VLC 2.2.1`` in ``node_modules/pw-wcjs-player/node_modules/wcjs-renderer/node_modules/WebChimera.js/build/Release/`` (where ``WebChimera.js.node`` is)

- Run ``nwjs``