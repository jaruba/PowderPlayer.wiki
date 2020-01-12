You can optionally start Powder Player with `--web-api` (a port can also be included `--web-api=8213`) to enable a Web API that allows remote actions.

**All routes support only GET requests.**

`/pause` - Pauses the current media

`/play` - Plays the current media

`/togglePause` - Pause / play the current media

`/next` - Start next item in playlist

`/prev` - Start previous item in playlist

`/item_data` - Get metadata for currently playing item (in JSON)

`/playlist` - Get an array of metadata for all items in playlist (in JSON)

`/progress` - Get current playback progress (from `0.0` to `1.0`)

`/time` - Get current playback time, in milliseconds

`/state` - Get current playback state (can be: NothingSpecial, Opening, Buffering, Playing, Paused, Stopped, Ended, Error)

`/add_playlist` - Supports passing a query string to it, if `url=` is set, it will add that URL to the playlist, if `file=` is set, it will add that file to the playlist

