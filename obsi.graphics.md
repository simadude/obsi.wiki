This is a 2D graphics module for drawing things on the screen, manipulating the screen offset and changing the palette.

File formats supported by the graphics module:
* NFP - a standard image format that stores each pixel in a hexadecimal character.
* ORLI - an image format developed for Obsi that uses bitwise Run-Length encoding to compress the NFP image.
* PAL - a csv file with 16 rows (for each color) and 3 columns (for rgb values).

Editors for the file formats:
* NFP - any text editor, but is mostly used by the built-in `paint` program in CraftOS.
* ORLI - no editor, only a [converter](https://pastebin.com/7YkuQmuh) for converting NFP into ORLI.
* PAL - any text editor or [ColSW](https://github.com/simadude/colorswitch).

Rendering APIs:
* `"pixelbox"` - developed by [9551-Dev](https://github.com/9551-Dev), uses some quantization methods with blit characters to enlarge the resolution by 2 pixels on width and 3 pixels on height.
* `"hmon"` - uses a normal way to draw the canvas by drawing them with empty characters with custom background.
* `"parea"` - similar to `"hmon"`, but actually uses some blit characters to make pixels appear like squares instead of 2:3 rectangles.

Functions of obsi.graphics:
|function|description|
|--------------|------------|
|[obsi.graphics.draw](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsdraw)|Draws an obsi.Image/obsi.Canvas object onto the canvas at certain coordinates and at any scale.|
|[obsi.graphics.newImage](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsnewImage)|Creates a new obsi.Image object that can be used for drawing on the canvas.|
|[obsi.graphics.newBlankImage](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsnewBlankImage)|Creates a new obsi.Image object with any width, height and color.|
|[obsi.graphics.newImagesFromTilesheet](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsnewImagesFromTilesheet)|Returns an array of obsi.Image objects that represent a tilesheet.|
|[obsi.graphics.newCanvas](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsnewCanvas)|Creates a new obsi.Canvas object.|
|[obsi.graphics.pixelToTermCoordinates](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicspixelToTermCoordinates)|Converts pixel coordinates from canvas to char coordinates.|
|[obsi.graphics.termToPixelCoordinates](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicstermToPixelCoordinates)|Converts char coordinates from terminal to pixel coordinates.|
|[obsi.graphics.setPaletteColor](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetPaletteColor)|Sets the palette index to an rgb value.|
|[obsi.graphics.offsetOrigin](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsoffsetOrigin)|Offsets the origin from the point it is.|
|[obsi.graphics.setOrigin](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetOrigin)|Sets the origin to a position specified.|
|[obsi.graphics.resetOrigin](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsresetOrigin)|Sets the origin to (1, 1).|
|[obsi.graphics.getOrigin](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetOrigin)|Returns the x and y position of the origin.|
|[obsi.graphics.getPixelWidth](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetPixelWidth)|Returns the width of the canvas.|
|[obsi.graphics.getPixelHeight](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetPixelHeight)|Returns the height of the canvas.|
|[obsi.graphics.getWidth](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetWidth)|Returns width of the terminal.|
|[obsi.graphics.getHeight](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetHeight)|Returns height of the terminal.|
|[obsi.graphics.getSize](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetSize)|Returns width and height of the terminal.|
|[obsi.graphics.getPixelSize](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetPixelSize)|Returns width and height of the canvas.|
|[obsi.graphics.setBackgroundColor](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetBackgroundColor)|Sets the background color to a color specified (affects text and the canvas).|
|[obsi.graphics.setForegroundColor](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetForegroundColor)|Sets the foreground color to a color specified (used primarly in text).|
|[obsi.graphics.point](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicspoint)|Puts a single pixel onto the canvas|
|[obsi.graphics.points](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicspoints)|Takes an array of tables with the size of two and puts them all onto the canvas.|
|[obsi.graphics.rectangle](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsrectangle)|Draws a rectangle (either filled or not) on the canvas.|
|[obsi.graphics.line](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsline)|Draws a line that connects two points on the canvas.|
|[obsi.graphics.write](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicswrite)|Writes a text onto the terminal. Beware that it uses terminal coordinates and not pixel coordinates.|
|[obsi.graphics.newPalette](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsnewPalette)|Creates a new obsi.Palette object.|
|[obsi.graphics.setPalette](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetPalette)|Sets the current palette of the terminal to obsi.Palette.|
|[obsi.graphics.clearPalette](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsclearPalette)|Clears the entire palette using `shell.run("clear", "palette")`.|
|[obsi.graphics.clear](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsclear)|Clears the whole canvas. Is already used internally so you probably don't need it.|
|[obsi.graphics.setRenderer](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetRenderer)|Changes the rendering API.|
|[obsi.graphics.getRenderer](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetRenderer)|Returns the name of the rendering API in use.|
|[obsi.graphics.setCanvas](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicssetCanvas)|Sets the current canvas to passed obsi.Canvas object. Resets to internal canvas if nil was passed.|
|[obsi.graphics.getCanvas](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsgetCanvas)|Returns the current canvas. May return internal canvas.|
|[obsi.graphics.flushCanvas](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsflushCanvas)|Draws the whole canvas onto the screen. Is used internally.|
|[obsi.graphics.flushText](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsflushText)|Draws all of the queued text onto the terminal. Is already used internally after obsi.graphics.flushCanvas.|
|[obsi.graphics.flushAll](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsflushAll)|Just calls obsi.graphics.flushCanvas and obsi.graphics.flushText.|
|[obsi.graphics.show](https://github.com/simadude/obsi/wiki/obsi.graphics#obsigraphicsshow)|Flickers the window onto the screen to update it.|

## Functions
### obsi.graphics.draw
Draws an obsi.Image object onto the canvas at certain coordinates and at any scale.

Declared as:
```lua
obsi.graphics.draw(image: obsi.Image, x: number, y: number, sx?: number, sy?: number)
```

### obsi.graphics.newImage
Creates a new obsi.Image object that can be used for drawing on the canvas.

Takes an `imagePath` argument to `.nfp` or `.orli` image file.

Declared as:
```lua
obsi.graphics.newImage(imagePath: string) -> obsi.Image
```

### obsi.graphics.newBlankImage
Creates a new obsi.Image object with any width, height and color.

Declared as:
```lua
obsi.graphics.newBlankImage(width: number, height: number, filler?: string|integer) -> obsi.Image
```

### obsi.graphics.newImagesFromTilesheet
Returns an array of obsi.Image objects that represent a tilesheet.

Declared as:
```lua
obsi.graphics.newImagesFromTilesheet(imagePath: string, tileWidth: number, tileHeight: number) -> obsi.Image
```

### obsi.graphics.newCanvas
Creates a new obsi.Canvas object with any width and height. Default size is set to be the internal canvas' dimensions.

Declared as:
```lua
obsi.graphics.newCanvas(width?: number, height?: number) -> obsi.Canvas
```

### obsi.graphics.pixelToTermCoordinates
Converts pixel coordinates from canvas to char coordinates.

Declared as:
```lua
obsi.graphics.pixelToTermCoordinates(x:number, y:number) -> number, number
```

### obsi.graphics.termToPixelCoordinates
Converts char coordinates from terminal to pixel coordinates.

Declared as:
```lua
obsi.graphics.termToPixelCoordinates(x:number, y:number) -> number, number
```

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

### obsi.graphics.getSize
Returns width and height of the terminal.

Declared as:
```lua
obsi.graphics.getSize() -> number, number
```

### obsi.graphics.getPixelSize
Returns width and height of the canvas.

Declared as:
```lua
obsi.graphics.getPixelSize() -> number, number
```

### obsi.graphics.setBackgroundColor
Sets the background color to a color specified (affects text and the canvas).

Declared as:
```lua
obsi.graphics.setBackgroundColor(color: string|integer)
```

### obsi.graphics.setForegroundColor
Sets the foreground color to a color specified (used primarly in text).

Declared as:
```lua
obsi.graphics.setForegroundColor(color: string|integer)
```

### obsi.graphics.point
Puts a single pixel onto the canvas

Declared as:
```lua
obsi.graphics.point(x: number, y: number)
```

### obsi.graphics.points
Takes an array of tables with the size of two and puts them all onto the canvas.

Declared as:
```lua
obsi.graphics.points({{x, y}, {x, y}, {x, y}, ...})
```

Usage:
```lua
obsi.graphics.points({{5, 5}, {10, 5}, {10, 10}, {5, 10}}) -- puts 4 points like corners of a square
```

### obsi.graphics.rectangle
Draws a rectangle (either filled or not) on the canvas.

Declared as:
```lua
obsi.graphics.rectangle(mode: "fill"|"line", x: number, y: number, width: number, height: number)
```

### obsi.graphics.line
Draws a line that connects two points on the canvas.

Declared as:
```lua
obsi.graphics.line({x, y}, {x, y})
```

### obsi.graphics.write
Writes a text onto the terminal. Beware that it uses terminal coordinates and not pixel coordinates.

Declared as:
```lua
obsi.graphics.write(text: string, x: integer, y: integer, fgColor?: string|integer, bgColor?: string|integer)
```

### obsi.graphics.newPalette
Creates a new obsi.Palette object.

Declared as:
```lua
obsi.graphics.newPalette(palettePath: string) -> obsi.Palette
```

### obsi.graphics.setPalette
Sets the current palette of the terminal to obsi.Palette.

Declared as:
```lua
obsi.graphics.setPalette(palette: obsi.Palette)
```

### obsi.graphics.clearPalette
Clears the entire palette using `shell.run("clear", "palette")`.

Declared as:
```lua
obsi.graphics.clearPalette()
```

### obsi.graphics.clear
Clears the whole canvas. Is already used internally so you probably don't need it.

Declared as:
```lua
obsi.graphics.clear()
```

### obsi.graphics.setRenderer
Changes the rendering API.

Declared as:
```lua
obsi.graphics.setRenderer(rend: "hmon"|"parea"|"pixelbox")
```

### obsi.graphics.getRenderer
Returns the name of the rendering API in use.

Declared as:
```lua
obsi.graphics.getRenderer() -> "hmon"|"parea"|"pixelbox"
```

### obsi.graphics.setCanvas
Sets the current canvas to passed obsi.Canvas object. Resets to internal canvas if nil was passed.

Declared as:
```lua
obsi.graphics.setCanvas(canvas?: obsi.Canvas)
```

### obsi.graphics.getCanvas
Returns the current canvas. May return internal canvas.

Declared as:
```lua
obsi.graphics.getCanvas() -> obsi.Canvas
```

### obsi.graphics.flushCanvas
Draws the whole canvas onto the screen. Is used internally.

Declared as:
```lua
obsi.graphics.flushCanvas()
```

### obsi.graphics.flushText
Draws all of the queued text onto the terminal. Is already used internally after obsi.graphics.flushCanvas.

Declared as:
```lua
obsi.graphics.flushText()
```

### obsi.graphics.flushAll
Just calls obsi.graphics.flushCanvas and obsi.graphics.flushText.

Declared as:
```lua
obsi.graphics.flushAll()
```

### obsi.graphics.show
Flickers the window onto the screen to update it. Supposed to be called internally so please don't use it.

Declared as:
```lua
obsi.graphics.show()
```
