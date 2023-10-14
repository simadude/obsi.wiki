# Welcome to the Obsi wiki!

This wiki is supposed to help a new developers of Obsi to figure out how does the game engine works without having to read the source code itself. 

Here are all of the Obsi modules:

* [obsi.audio](https://github.com/simadude/obsi/wiki/obsi.audio) - an audio module for obsi that includes most of the things you need to manually controlling the audio stuff.
* [obsi.graphics](https://github.com/simadude/obsi/wiki/obsi.graphics) - a 2D graphics module for drawing things on the screen, manipulating the screen offset and changing the palette. 
* [obsi.keyboard](https://github.com/simadude/obsi/wiki/obsi.keyboard) - keyboard module for checking what keys are down.
* [obsi.mouse](https://github.com/simadude/obsi/wiki/obsi.mouse) - mouse module for checking when the mouse was last time.
* [obsi.time](https://github.com/simadude/obsi/wiki/obsi.time) - module for checking the time since the game was launched.
* [obsi.system](https://github.com/simadude/obsi/wiki/obsi.system) - a module for quickly checking what host is running the game.

Some of the user-defined functions, all of them are called by obsi internally:

* `obsi.load` - is called when the game is just launched.
* `obsi.update` - is called for a fixed time update (it can be ran multiple times before the `obsi.draw`).
* `obsi.draw` - is called for drawing things onto the screen.
* `obsi.quit` - called when the game engine recieves a `terminate` event from the `os.pullEventRaw`.