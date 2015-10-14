
<br/>
powGlobals
--

Keeps additional data about the current playing video and playlist for ease of access. Some of these parameters are not always available as this object is reset and repopulated on playlist change (and sometimes even on playlist item change).

<br/>
**``powGlobals.current``**: sub-object that holds parameters regarding the currently playing video.

* ``current.byteLength``: size of currently playing video in bytes

* ``current.filename``:

* ``current.path``: absolute path to currently playing video

* ``current.firstPiece``: position of first download piece of the file (torrent only)

* ``current.lastPiece``: position of last download piece  of the file (torrent only)

<br/>
**``powGlobals.subtitles``**: sub-object that holds parameters related to subtitles

* ``subtitles.osToken``: authentication token for Open Subtitles, this is only available after the file hash has been calculated and the subtitles found

<br/>
**``powGlobals.torrent``**: sub-object that holds parameters related to the currently loaded torrent

* ``torrent.engine``: the ``peerflix`` module object (basically ``torrent-stream`` object)

* ``torrent.allPieces``: total number of download pieces

* ``torrent.lastDownload``: percent downloaded

* ``torrent.lastDownloadTime``: unix timestamp of the last time a download piece was received

* ``torrent.seeds``: current number of seeds

* ``torrent.serverReady``: `1` if the http streaming server is started, `0` if not

* ``torrent.hash``: infohash of current torrent

* ``torrent.hasVideo``: number of video files in the current torrent

* ``torrent.download``: number of downloaded pieces

<br/>
**``powGlobals.lists``**: sub-object that holds different types of lists

* ``lists.currentIndex``: index of currently running file (serves to find the file in the ``lists.files`` array)

<br/>
**``powGlobals.lists.files``**: array of files and additional information about them (torrent only)

* ``lists.files[i].byteLength``: file size in bytes

* ``lists.files[i].finished``: is `true` when the file has finished downloaded, `false` otherwise

* ``lists.files[i].index``: index pointing to the file at ``torrent.engine.files[i]``

* ``lists.files[i].isMedia``: returns `true` if the file is a video or audio, `false` otherwise

* ``lists.files[i].lastDownload``: percent downloaded from the file (`0` to `100`)

* ``lists.files[i].index``: index pointing to the file at ``torrent.engine.files[i]``

* ``lists.files[i].name``: filename

* ``lists.files[i].vIndex``: index pointing to the file at ``powGlobals.lists.videos[i]``

* ``lists.files[i].parts``: array of sequential downloaded parts (available only when the torrent has media files)

<br/>
**``powGlobals.lists.files[i].pieces``**: 

* ``lists.files[i].pieces.downloaded``: number of downloaded pieces for this file

* ``lists.files[i].pieces.first``: position of first piece in the torrent

* ``lists.files[i].pieces.last``: position of last piece in the torrent

<br/>
**``powGlobals.lists.media``**: array of video files and additional information about them

* ``lists.media[i].byteLength``: file size in bytes

* ``lists.media[i].filename``: 

* ``lists.media[i].index``: index pointing to the file at ``powGlobals.lists.files[i]``

* ``lists.media[i].lastSent``: last percent sent to player (for the cache bar, from `0.0` to `1.0`)

* ``lists.media[i].path``: absolute path to the file on disk

* ``lists.media[i].isVideo``: boolean, true means it's a video file

* ``lists.media[i].isAudio``: boolean, true means it's an audio file

<br/>
player
--

Simply holds the object for the [WebChimera.js Player JS API](https://github.com/jaruba/wcjs-player/wiki/JavaScript-API).

<br/>
torrent
--

* ``isReady``: boolean, `false` if not ready yet, `true` if ready

* ``engine.kill(engine)``: send the ``powGlobals.torrent.engine`` object or any ``peerflix`` object to it in order to destroy the instance and remove all the files asynchronously

* ``flood.pause()``: pauses flooding (starts download speed pulsing), drastically reduces download speed by downloading only with the minimum required for continual streaming or a decent download speed for non-video torrents, this prevents network flooding.

* ``flood.start()``: permits network flooding (stops download speed pulsing), this will download with the maximum speed available.

<br/>
dlna
--

* ``findClient()``: starts the dlna instance, this will automatically attempt to find a dlna compatible device on the network, connect to it and start streaming the current video

* ``play(n)``: if dlna is started, it will start streaming the n-th video in the playlist

* ``stop()``: stops dlna casting and returns to default player mode

<br/>
**``dlna.instance``**

* ``instance.controls``: holds the ``client`` object demonstrated in [this README.md](https://github.com/jaruba/node-upnp-mediarenderer-client#usage) from the ``node-upnp-mediarenderer-client`` module

* ``instance.clients``: array, holds all the clients discovered through ssdp

* ``instance.paused``: boolean, `false` if playing, `true` if pause

* ``instance.started``: boolean, `false` if not started, `true` if started

* ``instance.casting``: `0` if not casting, `1` if casting

* ``instance.localIp``: your local network IP address

<br/>
ui
--

**``ui.goto``**

* ``goto.mainMenu(nextTorrent)``: stops playing the video or torrent and returns to main menu, if ``nextTorrent``, then it will start playing it

* ``goto.torrentData()``: pauses the video and goes to Torrent Data screen

<br/>
**``ui.buttons``**: actions of the Torrent Data file buttons

* ``buttons.play(int)``: starts downloading the n-th file in the torrent

* ``buttons.pause(int)``: pauses download for the n-th file in the torrent

* ``buttons.settings(int)``: shows the settings window for the n-th file in the torrent

<br/>
win
--
Window related methods and parameters.

* ``focused``: boolean, `true` if window is focused, `false` if not

* ``onTop``: boolean, `true` if window is set to always on top, `false if not

* ``closeProcedure()``: closes the window in the ordinary manor of the app (same as clicking the close button)

* ``exitApp(int)``: forcefully closes the app ignoring all usual procedures in n milliseconds

* ``gui``: holds the [NW.js Window object](https://github.com/nwjs/nw.js/wiki/window)

<br/>
**`win.frame`**: frame related methods (only works if window is set to always on top)

* ``frame.hide()``: hides the frame

* ``frame.show()``: shows the frame

<br/>
**`win.position`**

* ``position.center()``: centers the app window in the current screen

* ``position.resizeInBounds(width, height)``: resize the window to the new width and height while also keeping the window from going off screen

<br/>
**`win.title`**

* ``title.center(str)``: sets the new title and centers it in the window header

* ``title.left(str)``: sets the new title and aligns it to the left of the window header

<br/>
scan
--

* ``library()``: scans the library folder (by default the same as the download folder) in order to find missing videos from your playlist (usually episodes)

* ``server()``: scans the server in order to find missing videos from your playlist (usually episodes, based on what other users watch in similar playlists)

<br/>
load
--

* ``url(str)``: give it a url/magnet link or absolute path to a video/torrent and it will start playing it

* ``multiple(arr)``: give it an array of urls/magnet links or absolute paths to a videos/torrents and it will add them to a playlist, then play the first one

* ``playlistItem(str)``: adds the url/magnet link or absolute path to a video/torrent to the currently running playlist

<br/>
utils
--

* ``closest(num,arr)``: get closest number from array

* ``sleep``: holds the [computer-sleep module object](https://github.com/jaruba/computer-sleep#prevent-computer-or-display-sleep-with-html5javascript)

* ``checkInternet``: checks if internet is connected, [example usage in my Stack Overflow answer](http://stackoverflow.com/questions/15270902/check-for-internet-connectivity-in-nodejs/28718235#28718235)

* ``isJsonString(str)``: returns `true` if the string has been JSON stringified, `false` if not

* ``resetPowGlobals()``: resets the entire ``powGlobals`` object

* ``processArgs(arr)``: processes the command line arguments from the array passed to it and saves them, these will be loaded in the first video after this method has been called

* ``checkUpdates()``: checks for new app releases and prompts for download if a new version is found

<br/>
**``utils.fs``**: methods related to the file system

* ``fs.dirExists(path,cb)``: asynchronously check if a dir exists, creates it if it does not exist

* ``fs.size(path)``: get size of file in bytes

* ``fs.getReadableSize(int)``: converts bytes to human readable string

* ``fs.paths.vlc()``: returns the path to VLC (if found on the system)

<br/>
**``utils.sorting``**: methods related to array sorting by filenames, both methods support a ``logic`` parameter, this can be `1` or `2`, `1` sorts by array element directly, while `2` sorts by the name parameter of each array element

* ``sorting.episodes(arr,logic)``: sort by episode names

* ``sorting.naturalSort(arr,logic)``: sort with the Natural Sort algorithm

<br/>
**``utils.parser(str)``**: 

* ``parser(str).webize()``: makes the given path web friendly, which means that for local absolute paths, it adds ``file:///`` to the beginning, this is required in order to play local videos with ``WebChimera.js``

* ``parser(str).deWebize()``: ensures the given path is an absolute path and not a "webized" path (removes ``file:///`` if found)

* ``parser(str).filename()``: returns the filename from a given path

* ``parser(str).name()``: parses a filename or path and returns the video title

* ``parser(str).showName()``: returns the TV Show title, if there is one, otherwise returns the same string

* ``parser(str).shortSzEp()``: returns the season + episode match from the filename/path in the form of "S01E03"

* ``parser(str).season()``: returns the season from the filename/path as an integer

* ``parser(str).episode()``: returns the episode from the filename/path as an integer

* ``parser(str).cleanName()``: rigorously cleans the filename (without removing the extension)
