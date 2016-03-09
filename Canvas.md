> [Wiki](Home) ▸ Base Classes ▸ **Canvas**

## Description

The `Canvas` class is a controller for a `canvas` element and is used to draw using an animation loop. Transformations can be applied thru the `transform` property. It also contains methods for converting coordinates between user space and world space.

## Constructor

```js
var canvas = new Tetragon.Canvas({
	element: null,
	tick: function (dt, info) {},
	draw: function (ctx, info) {},
	framerate: 1.0 / 120.0,
	autoClear: true,
	origin: new Tetragon.Vector(0.5, 0.5),
	scale: new Tetragon.Vector(1.0, 1.0),
});
```

**`element`**

The canvas element to create the controller for.

**`tick`**

The function used to update the canvas objects. The first argument `dt` is a time step in seconds by which the objects should be updated.

The rate is "constant", which means that `dt` always has the same value if `framerate` is set to a value greater than 0. If `framerate` is set to 0, `tick` is linked to `draw` and uses the animation framerate.

**`draw`**

The function used to draw on the canvas. The first argument `ctx` is the context to draw on. Calls are fired using [window.requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame), so the function may not be called when the browser tab is inactive, or the canvas element is not in view. As the `tick` callback is linked to this, the whole animation eventually stops.

**`framerate `**

The framerate used for the `tick` callback. If this value is greater than 0, the `tick` rate is constant. If the value is set to 0, the tick rate is liked to the drawing framerate.

**`autoClear `**

If set to `true` (default), the canvas is cleared before every call to `draw`.

**`origin `**

The relative center of the canvas. This option is ignored if the [`transform`](#transform) property is set.

**`scale`**

The default scale. This option is ignored if the [`transform`](#transform) property is set.

## Properties

`Tetragon.Rect` **`viewport`** (readonly)

Returns the canvas size.

`Tetragon.Matrix` **`transform`**

Sets or gets the canvas transformation.

`Tetragon.Matrix` **`inverseTransform `**

Gets the inverse of `transform`.

## Methods

**`startAnimating()`**

Start animating.

**`stopAnimating()`**

Stop animating.

`Tetragon.vector` **`offsetFromEvent(Event e)`**

Given a mouse or touch event, it returns the pixel offset relative to the canvas element's top left corner.

`Tetragon.vector` **`worldPositionFromOffset(Tetragon.Vector offset)`**

Returns the "world coordinates" for an offset relative to the canvas element's top left corner.

`Tetragon.vector` **`offsetFromWorldPosition(Tetragon.Vector offset)`**

Returns the offset relative to the canvas element's top left corner from "world coordinates". This is the inverse of `worldPositionFromOffset `

**`pushMatrix()`**

Saves the current transformation.

**`popMatrix()`**

Restores the previous saved transformation.

**`redraw()`**

Calls the `draw` callback manually. Usefull when the animation is stopped.

**`clear()`**

Clears the canvas manually.
