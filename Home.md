# Building Powder Player

**!!!** Notes:

- cloning might take a very long time due to some very large files that have been recently removed from the repo

- in order to be able to use vlc instead of the internal player you will also need to add the vlc executable in the same folder with ``WebChimera.js.node`` (required only on Windows)

## Requirements

### Windows

- [NW.js v0.12.3 - Win 32bit](http://dl.nwjs.io/v0.12.3/nwjs-v0.12.3-win-ia32.zip)

### OSX

- [NW.js v0.12.3 - OSX 64bit](http://dl.nwjs.io/v0.12.3/nwjs-v0.12.3-osx-x64.zip)

### Linux

- For the moment, you will also need to have VLC installed: ``$ sudo apt-get vlc``

- [NW.js v0.12.3 - Linux 64bit](http://dl.nwjs.io/v0.12.3/nwjs-v0.12.3-linux-x64.tar.gz)

## Cross-platform Instructions

- ``git clone --recursive https://github.com/jaruba/PowderPlayer.git``

- ``cd PowderPlayer``

- ``npm install``

- Unpack ``NW.js v0.12.3`` in the same folder
