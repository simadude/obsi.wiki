This module is designed for playing noteblock music. Some of the stuff was made specifically for the developer to handle themselves.

Here are some file formats that are supported:
* NBS - Note Block Studio format that is used by Open Note Block Studio.
* ONB - Obsi Note Block format that was designed specifically for Obsi game engine.

Editors for the supported file formats:
* NBS - [Open Note Block Studio](https://opennbs.org/)
* ONB - Any text editor, this is a text format that was made for easy editing.

Functions of obsi.audio:
|function|description|
|--------------|------------|
|[obsi.audio.playNote](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioplayNote)|Plays a single note of any instrument, with any pitch, after any or none delay|
|[obsi.audio.playSound](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioplaySound)|Same as obsi.audio.playNote, but plays any sound using Speaker.playSound|
|[obsi.audio.isAvailable](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioisAvailable)|Checks if Obsi can use any of the speakers attached.|
|[obsi.audio.refreshChannels](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiorefreshChannels)|Refreshes the list of speakers (channels).|
|[obsi.audio.getChannelCount](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiogetChannelCount)|Returns the number of speakers (channels) that Obsi can use.|
|[obsi.audio.notesPlaying](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudionotesPlaying)|Returns the number of notes that are queued for playing using audio.playNote|
|[obsi.audio.newSound](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudionewSound)|Creates a new obsi.Audio object that can be used later to play music.|
|[obsi.audio.play](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioplay)|Plays an obsi.Audio object with optional looping.|
|[obsi.audio.stop](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiostop)|Stops playing the music. If the obsi.Audio is provided, then all of the playing instances are stopped.|
|[obsi.audio.isID](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioisID)|Checks if the playing music at the specific ID is indeed the obsi.Audio object.|
|[obsi.audio.pause](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiopause)|Pauses the playing music. If the obsi.Audio is provided, then all of the playing instances are paused.|
|[obsi.audio.unpause](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiounpause)|Unpauses the paused music. If the obsi.Audio is provided, then all of the paused instances are unpaused.|
|[obsi.audio.isPaused](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudioisPaused)|Checks if the music at the specific ID is paused or not. Will return false if there is no song at that ID.|
|[obsi.audio.setVolume](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiosetVolume)|Sets the volume at the specific ID is paused or not. If obsi.Audio is provided, then will set the volume of every playing audio of that source.|
|[obsi.audio.getVolume](https://github.com/simadude/obsi/wiki/obsi.audio#obsiaudiogetVolume)|Returns the volume at the specific ID. Returns 0 if audiobuffer at the ID is empty.|

## Functions
### obsi.audio.playNote
Plays a single note of any instrument, with any pitch, after any or none delay.

Declared as:
```lua
obsi.audio.playNote(channel: integer, instrument: string, pitch: number, volume?: number, latency?: number)
```

### obsi.audio.playSound
Same as obsi.audio.playNote, but plays any sound using `Speaker.playSound`

Declared as:
```lua
obsi.audio.playSound(channel: integer, sound: string, pitch: number, volume?: number, latency?: number)
```

### obsi.audio.isAvailable
Checks if Obsi can use any of the speakers attached.

Declared as:
```lua
obsi.audio.isAvailable() -> boolean
```

### obsi.audio.refreshChannels
Refreshes the list of speakers (channels).

Declared as:
```lua
obsi.audio.refreshChannels()
```

### obsi.audio.getChannelCount
Returns the number of speakers (channels) that Obsi can use.

Declared as:
```lua
obsi.audio.getChannelCount() -> number
```

### obsi.audio.notesPlaying
Returns the number of notes that are queued for playing using `audio.playNote`

Declared as:
```lua
obsi.audio.notesPlaying() -> number
```

### obsi.audio.newSound
Creates a new obsi.Audio object that can be used later to play music.

Declared as:
```lua
obsi.audio.newSound(soundPath: string) -> obsi.Audio
```

### obsi.audio.play
Plays an `obsi.Audio` object with optional looping. Returns the ID where the audio is playing in the audiobuffer.

Declared as:
```lua
obsi.audio.play(source: obsi.Audio, loop?: boolean) -> number
```

### obsi.audio.stop
Stops playing the music. If the `obsi.Audio` is provided, then all of the playing instances are stopped.

Declared as:
```lua
obsi.audio.stop(source: obsi.Audio)
-- or
obsi.audio.stop(id: number)
```

### obsi.audio.isID
Checks if the playing music at the specific ID is indeed the `obsi.Audio` object.

Declared as:
```lua
obsi.audio.isID(source: obsi.Audio, id: integer) -> boolean
```

### obsi.audio.pause
Pauses the playing music. If the `obsi.Audio` is provided, then all of the playing instances are paused.

Declared as:
```lua
obsi.audio.pause(source: obsi.Audio)
-- or
obsi.audio.pause(id: integer)
```

### obsi.audio.unpause
Unpauses the paused music. If the `obsi.Audio` is provided, then all of the paused instances are unpaused.

Declared as:
```lua
obsi.audio.unpause(source: obsi.Audio)
-- or
obsi.audio.unpause(id: integer)
```

### obsi.audio.isPaused
Checks if the music at the specific ID is paused or not. Will return false if there is no song at that ID.

Declared as:
```lua
obsi.audio.isPaused(id: integer) -> boolean
```

### obsi.audio.setVolume
Sets the volume at the specific ID is paused or not. If `obsi.Audio` is provided, then will set the volume of every playing audio of that source.

Declared as:
```lua
obsi.audio.setVolume(source: obsi.Audio, volume: number)
-- or
obsi.audio.setVolume(id: integer, volume: number)
```

### obsi.audio.getVolume
Returns the volume at the specific ID. Returns 0 if audiobuffer at the ID is empty.

Declared as:
```lua
obsi.audio.getVolume(id: integer) -> number
```
