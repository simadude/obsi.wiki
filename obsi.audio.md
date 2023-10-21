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
|obsi.audio.playNote|Plays a single note of any instrument, with any pitch, after any or none delay|
|obsi.audio.playSound|Same as obsi.audio.playNote, but plays any sound using Speaker.playSound|
|obsi.audio.isAvailable|Checks if Obsi can use any of the speakers attached.|
|obsi.audio.refreshChannels|Refreshes the list of speakers (channels).|
|obsi.audio.getChannelCount|Returns the number of speakers (channels) that Obsi can use.|
|obsi.audio.notesPlaying|Returns the number of notes that are queued for playing using audio.playNote|
|obsi.audio.newSound|Creates a new obsi.Audio object that can be used later to play music.|
|obsi.audio.play|Plays an obsi.Audio object with optional looping.|
|obsi.audio.stop|Stops playing the music. If the obsi.Audio is provided, then all of the playing instances are stopped.|
|obsi.audio.isID|Checks if the playing music at the specific ID is indeed the obsi.Audio object.|
|obsi.audio.pause|Pauses the playing music. If the obsi.Audio is provided, then all of the playing instances are paused.|
|obsi.audio.unpause|Unpauses the paused music. If the obsi.Audio is provided, then all of the paused instances are unpaused.|
|obsi.audio.isPaused|Checks if the music at the specific ID is paused or not. Will return false if there is no song at that ID.|
|obsi.audio.setVolume|Sets the volume at the specific ID is paused or not. If obsi.Audio is provided, then will set the volume of every playing audio of that source.|
|obsi.audio.getVolume|Returns the volume at the specific ID. Returns 0 if audiobuffer at the ID is empty.