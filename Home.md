# Building Powder Player

## Requirements

### Windows

- [Node.js](https://nodejs.org/en/download/)

- Set Environment Variable: ``$ set npm_config_arch="ia32"``

### OSX

- [Node.js](https://nodejs.org/en/download/)

### Linux

- [Node.js](https://nodejs.org/en/download/)

- VLC installed: ``$ sudo apt-get vlc``

## Cross-platform Instructions

```
git clone --recursive https://github.com/jaruba/PowderPlayer.git
cd PowderPlayer
npm install
bower install
grunt deps
```