This is a module for Obsi that is used to manage the state of the game and its scenes.

Functions of obsi.graphics:
|function|description|
|--------------|------------|
|[obsi.state.newScene](https://github.com/simadude/obsi/wiki/obsi.state#obsistatenewScene)|Creates a new obsi.Scene object.|
|[obsi.state.getScene](https://github.com/simadude/obsi/wiki/obsi.state#obsistategetScene)|Returns an existing obsi.Scene object by its name, will return nil if the scene with this name doesn't exist.|
|[obsi.state.setScene](https://github.com/simadude/obsi/wiki/obsi.state#obsistatesetScene)|Sets the field of the private scenes table to a passed scene. Will remove a scene from that field if the passed scene is nil.|
|[obsi.state.everyScene](https://github.com/simadude/obsi/wiki/obsi.state#obsistateeveryScene)|Basically just `pairs()` iterator.|
|[obsi.state.setGlobal](https://github.com/simadude/obsi/wiki/obsi.state#obsistatesetGlobal)|Sets a variable to some value. Doesn't pollute the global environment.|
|[obsi.state.getGlobal](https://github.com/simadude/obsi/wiki/obsi.state#obsistategetGlobal)|Gets a variable under specific name.|

## Functions
### obsi.state.newScene
Creates a new obsi.Scene object.

Declared as:
```lua
state.newScene(sceneName: string) -> obsi.Scene
```

### obsi.state.getScene
Returns an existing obsi.Scene object by its name, will return nil if the scene with this name doesn't exist.

Declared as:
```lua
state.getScene(sceneName: string) -> obsi.Scene?
```

### obsi.state.setScene
Sets the field of the private scenes table to a passed scene. Will remove a scene from that field if the passed scene is nil.

Declared as:
```lua
state.setScene(sceneName: string, scene: obsi.Scene?)
```

### obsi.state.everyScene
Basically just `pairs()` iterator.

Declared as:
```lua
state.everyScene() -> function
```

### obsi.state.setGlobal
Sets a variable to some value. Doesn't pollute the global environment.

Declared as:
```lua
state.setGlobal(name: string, val: any)
```

### obsi.state.getGlobal
Gets a variable under specific name.

Declared as:
```lua
state.getGlobal(name: string) -> any
```