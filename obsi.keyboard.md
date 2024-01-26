This is a keyboard module for checking whether the keyboard key is down.

Functions of obsi.keyboard:
|function|description|
|--------------|------------|
|[obsi.keyboard.isDown](https://github.com/simadude/obsi/wiki/obsi.keyboard#obsikeyboardisDown)|Returns true if the key is held down.|
|[obsi.keyboard.isScancodeDown](https://github.com/simadude/obsi/wiki/obsi.keyboard#obsikeyboardisDown)|Returns true if the key under the scancode is held down.|

## Functions
### obsi.keyboard.isDown
Returns true if the key is held down.

Declared as:
```lua
obsi.keyboard.isDown(key: string) -> boolean
```

### obsi.keyboard.isScancodeDown
Returns true if the key under the scancode is held down.

Declared as:
```lua
obsi.keyboard.isScancodeDown(scancode: number) -> boolean
```
