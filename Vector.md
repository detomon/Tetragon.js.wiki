> [Wiki](Home) ▸ **Vector**

## Description

The `Vector` class is a container for a 2-component vector with coordinates `x` and `y`.

## Constructor

The parameters `x` and `y` are optional. If not given, the values default to 0.

```js
var vec = new Tetragon.Vector(x, y);
```

## Methods

**`Vector add(Vector vec)`**

Add components of `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.add(new Tetragonal.Vector(6, 7));
// vec2.x = 9; vec2.y = 11;
```
