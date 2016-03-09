> [Wiki](Home) ▸ Base Classes ▸ **Matrix**

## Description

The `Matrix` class defines a 3x2 matrix composed of a rotation/scale and translation part.

## Constructor

The parameter `values` is optional. The argument order is the same as for the canvas element's [`setTransform`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/setTransform) method. If omitted, the matrix is initialized as identity matrix (`[1, 0, 0, 1, 0, 0]`).

```js
var matrix = new Tetragon.Matrix([Array values]);
```

## Properties

The indexes 0 to 5 contain the matrix components `m11, m12, m21, m22, dx, dy`.

```js
var matrix = new Tetragon.Matrix();
// scale and translate
matrix[0] = 0.5;
matrix[3] = 0.5;
matrix[4] = 10;
matrix[5] = -17;
```

## Methods

**`translate(Vector translation)`**

Translates the matrix by `translation`.

```js
var matrix = new Tetragon.Matrix();
matrix.translate(new Tetragon.Vector(-20, 15));
```

**`scale(Vector scale)`**

Scales the matrix by `scale`.

```js
var matrix = new Tetragon.Matrix();
matrix.scale(new Tetragon.Vector(-0.5, 0.5));
```

**`rotate(Vector degrees)`**

Rotates the matrix by `degrees` counterclockwise.

```js
var matrix = new Tetragon.Matrix();
matrix.rotate(30);
```

**`Vector/Matrix mult(Vector/Matrix value)`**

Multiplies the matrix by a vector or another matrix.

```js
var matrix = new Tetragon.Matrix();
matrix.scale(new Tetragon.Vector(0.25, 2));
var vec = matrix.mult(new Tetragon.Vector(34, -50));
// vec.x = 8.5; vec.y = -100;
```

```js
var matrix = new Tetragon.Matrix();
matrix.scale(new Tetragon.Vector(0.25, 2));
var matrix2 = new Tetragon.Matrix();
matrix2.translate(new Tetragon.Vector(-40, 90));
var matrix3 = matrix.mult(matrix2);
```

**`invert()`**

Creates the inverted matrix.

```js
var matrix = new Tetragon.Matrix();
matrix.scale(0.5).rotate(30);
var matrix2 = matrix.invert();
```

**`Matrix copy()`**

Creates a copy of the matrix.

```js
var matrix = new Tetragon.Matrix();
var matrix2 = matrix.copy();
```

**`setContextTransform(CanvasContext2D ctx)`**

Sets the transformation of a canvas 2D context.

```js
var matrix = new Tetragon.Matrix();
matrix.rotate(-20);

var canvas = document.getElementById('canvas');
var ctx = canvas.getContext('2d');
matrix.setContextTransform(ctx);
```
