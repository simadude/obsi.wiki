# obsi.audio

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
|audio.playNote|Plays a single note of any instrument, with any pitch, after any or none delay|
|audio.isAvailable|Checks if Obsi can use any of the speakers attached.|
|audio.refreshChannels|Refreshes the list of speakers (channels).|
|audio.getChannelCount|Returns the number of speakers (channels) that Obsi can use.|
|audio.notesPlaying|Returns the number of notes that are queued for playing using audio.playNote|
|audio.newSound|Creates a new obsi.Audio object that can be used later to play music.|
|audio.play|Plays an obsi.Audio object with optional looping.|
|audio.stop|Stops playing the music. If the obsi.Audio is provided, then all of the playing instances are stopped.|
|audio.pause|Pauses the playing music. If the obsi.Audio is provided, then all of the playing instances are paused.|
|audio.unpause|Unpauses the paused music. If the obsi.Audio is provided, then all of the paused instances are unpaused.|
|audio.isID|Checks if the playing music at the specific ID is indeed the obsi.Audio object.|
|audio.isPaused|Checks if the music at the specific ID is paused or not. Will return false if there is no song at that ID.|