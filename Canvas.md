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
	scale: null,
	autoSetHeight: false, // true for IE < 11
});
```

**`element`**

The canvas element to create the controller for.

**`tick`**

The function used to update the canvas objects. The first argument `dt` is a time step in seconds by which the objects should be updated. The rate is "constant", which means that `dt` always has the same value. This value can be adjusted by the `framerate` option.

**`draw`**

The function used to draw on the canvas. The first argument `ctx` is the context to draw on. Calls are fired with [window.requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame), so the function may not be called when the browser tab is inactive, or the canvas element is not in view. As the `tick` callback is linked to this, the whole animation eventually stops.

**`framerate `**

The framerate used for the `tick` callback. If this value is 0, the tick rate is liked to the drawing framerate.

**`autoClear `**

If set to `true` (default), the canvas is cleared before every call to `draw`.

**`origin `**

The relative center of the canvas. This option is ignored if the [`transform`](#transform) property is set.

**`scale`**

The default scale vector. This option is ignored if the [`transform`](#transform) property is set.

**`autoSetHeight`**

If set to `true`, the canvas element's height is updated via CSS automatically on window resize to keep the ratio. This is not necessary on modern browsers (as usual, this includes all except IE < 11), as this also can be achieved with CSS by setting `style="width: 100%" height: auto"` on the canvas element. Default is `false` except for IE < 11.

## Properties

`Tetragon.Rect` **`viewport`** (readonly)

Returns the canvas size.

`Tetragon.Matrix` **`transform`**

Sets or gets the canvas transformation.

`Tetragon.Matrix` **`inverseTransform `**

Gets the inverse transform of `transform`.

## Methods

**`startAnimating()`**

Start animating.

**`stopAnimating()`**

Stop animating.

`Tetragon.vector` **`offsetFromEvent(Event e)`**

Given a mouse or touch event, this function returns the pixel offset relative to the canvas element's top left corner.

`Tetragon.vector` **`worldPositionFromOffset(Tetragon.Vector offset)`**

This function returns the "world coordinates" for an offset relative to the canvas element's top left corner.

`Tetragon.vector` **`offsetFromWorldPosition(Tetragon.Vector offset)`**

This function returns the offset relative to the canvas element's top left corner from "world coordinates".

**`pushMatrix()`**

Saves current transformation and creates a copy of the `transform` property.

**`popMatrix()`**

Restores the previous saved transformation.

**`redraw()`**

Calls the `draw` callback.

**`clear()`**

Clears canvas.