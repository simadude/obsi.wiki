This is a 2D graphics module for drawing things on the screen, manipulating the screen offset and changing the palette.

File formats supported by the graphics module:
* NFP - a standard image format that stores each pixel in a hexadecimal character.
* ORLI - an image format developed for Obsi that uses bitwise Run-Length encoding to compress the NFP image.
* PAL - a csv file with 16 rows (for each color) and 3 columns (for rgb values).

Editors for the file formats:
* NFP - any text editor, but is mostly used by the built-in `paint` program in CraftOS.
* ORLI - no editor, only a converter to convert NFP into ORLI.
* PAL - any text editor or [ColSW](https://github.com/simadude/colorswitch).

Rendering APIs:
* `"pixelbox"` - developed by [9551-Dev](https://github.com/9551-Dev), uses some quantization methods with blit characters to enlarge the resolution by 2 pixels on width and 3 pixels on height.
* `"hmon"` - uses a normal way to draw the canvas by drawing them with empty characters with custom background.
* `"parea"` - similar to `"hmon"`, but actually uses some blit characters to make pixels appear like squares instead of 2:3 rectangles.

Functions of obsi.graphics:
|function|description|
|--------------|------------|
|obsi.graphics.setPaletteColor|Sets the palette index to an rgb value.|
|obsi.graphics.offsetOrigin|Offsets the origin from the point it is.|
|obsi.graphics.setOrigin|Sets the origin to a position specified.|
|obsi.graphics.resetOrigin|Sets the origin to (1, 1).|
|obsi.graphics.getOrigin|Returns the x and y position of the origin.|
|obsi.graphics.getPixelWidth|Returns the width of the canvas.|
|obsi.graphics.getPixelHeight|Returns the height of the canvas.|
|obsi.graphics.getWidth|Returns width of the terminal.|
|obsi.graphics.getHeight|Returns height of the terminal.|
|obsi.graphics.getSize|Returns width and height of the terminal.|
|obsi.graphics.getPixelSize|Returns width and height of the canvas.|
|obsi.graphics.setBackgroundColor|Sets the background color to a color specified (affects text and the canvas).|
|obsi.graphics.setForegroundColor|Sets the foreground color to a color specified (used primarly in text).|
|obsi.graphics.point|Puts a single pixel onto the canvas|
|obsi.graphics.points|Takes an array of tables with the size of two and puts them all onto the canvas.|
|obsi.graphics.rectangle|Draws a rectangle (either filled or not) on the canvas.|
|obsi.graphics.line|Draws a line that connects two points on the canvas.|
|obsi.graphics.newImage|Creates a new obsi.Image object that can be used for drawing on the canvas.|
|obsi.graphics.newBlankImage|Creates a new obsi.Image object with any width, height and color.|
|obsi.graphics.newImagesFromTilesheet|Returns an array of obsi.Image objects that represent a tilesheet.|
|obsi.graphics.draw|Draws an obsi.Image object onto the canvas at certain coordinates and at any scale.|
|obsi.graphics.write|Writes a text onto the terminal. Beware that it uses terminal coordinates and not pixel coordinates.|
|obsi.graphics.newPalette|Creates a new obsi.Palette object.|
|obsi.graphics.setPalette|Sets the current palette of the terminal to obsi.Palette.|
|obsi.graphics.clearPalette|Clears the entire palette using `shell.run("clear", "palette")`.|
|obsi.graphics.clear|Clears the whole canvas. Is already used internally so you probably don't need it.|
|obsi.graphics.setRenderer|Changes the rendering API.|
|obsi.graphics.getRenderer|Returns the name of the rendering API in use.|
|obsi.graphics.flushCanvas|Draws the whole canvas onto the screen. Is used internally.|
|obsi.graphics.flushText|Draws all of the queued text onto the terminal. Is already used internally after obsi.graphics.flushCanvas.|
|obsi.graphics.flushAll|Just calls obsi.graphics.flushCanvas and obsi.graphics.flushText.|
|obsi.graphics.show|Flickers the window onto the screen to update it.|

## Functions
### obsi.graphics.setPaletteColor
Sets the palette index to an rgb value.
Uses a color from the global `colors` module, or a hex character.

Declared as:
```lua
obsi.graphics.setPaletteColor(color: string|integer, r: number, g: number, b: number)
```

Usage:
```lua
obsi.graphics.setPaletteColor(colors.green, 0, 1, 0)
-- is the same as
obsi.graphics.setPaletteColor("d", 0, 1, 0)
```


### obsi.graphics.offsetOrigin
Offsets the origin from the point it is.

Declared as:
```lua
obsi.graphics.offsetOrigin(x: number, y: number)
```

### obsi.graphics.setOrigin
Sets the origin to a position specified.

Declared as:
```lua
obsi.graphics.setOrigin(x: number, y: number)
```

### obsi.graphics.resetOrigin
Sets the origin to (1, 1).

Declared as:
```lua
obsi.graphics.resetOrigin()
```

### obsi.graphics.getOrigin
Returns the x and y position of the origin.

Declared as:
```lua
obsi.graphics.getOrigin() -> number, number
```

### obsi.graphics.getPixelWidth
Returns the width of the canvas.

Declared as:
```lua
obsi.graphics.getPixelWidth() -> number
```

### obsi.graphics.getPixelHeight
Returns the height of the canvas.

Declared as:
```lua
obsi.graphics.getPixelHeight() -> number
```

### obsi.graphics.getWidth
Returns width of the terminal.

Declared as:
```lua
obsi.graphics.getWidth() -> number
```

### obsi.graphics.getHeight
Returns height of the terminal.

Declared as:
```lua
obsi.graphics.getHeight() -> number
```
