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

**`Vector sub(Vector vec)`**

Subtract components of `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.sub(new Tetragonal.Vector(6, 7));
// vec2.x = -3; vec2.y = -3;
```

**`Vector inc(Vector vec)`**

Increment by components of `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
vec.inc(new Tetragonal.Vector(6, 7));
// vec.x = 9; vec.y = 11;
```

**`Vector dec(Vector vec)`**

Decrement by components of `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
vec.dec(new Tetragonal.Vector(6, 7));
// vec.x = -3; vec.y = -3;
```

**`Vector mult(a)`**

Multiply by scalar value `a`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.mult(2);
// vec2.x = 6; vec2.y = 8;
```

**`Vector multVec(Vector vec)`**

Multiply component-wise with `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.multVec(new Tetragon.Vector(2, 0.5));
// vec2.x = 6; vec2.y = 2;
```

**`Vector div(a)`**

Divide by scalar value `a`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.div(2);
// vec2.x = 1.5; vec2.y = 2;
```

**`Vector divVec(Vector vec)`**

Divide component-wise by `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.divVec(new Tetragon.Vector(2, 0.5));
// vec2.x = 1.5; vec2.y = 8;
```

**`Vector negate()`**

Create vector with negated components.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.negate();
// vec2.x = -3; vec2.y = -4;
```

**`Vector length()`**

Get magnitude of vector.

```js
var vec = new Tetragon.Vector(3, 4);
var len = vec.length();
// len = 5;
```

**`Vector lengthSquared()`**

Get squared magnitude of vector.

```js
var vec = new Tetragon.Vector(3, 4);
var len = vec.length();
// len = 25;
```

**`Vector normalize([len])`**

Create normalized vector. If `len` is omitted, the magnitude of the resulting vector will be `1` otherwise `len`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.normalize();
// vec2.x = 0.6; vec2.y = 0.8;
```

**`Vector dot(Vector vec)`**

Get dot product of vector and `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var dot = vec.dot(new Tetragon.Vector(-2, 5));
// dot = 14;
```

**`Vector reflect(Vector wall)`**

Create resulting vector when reflecting at `wall`, which is a vector pointing away from the wall. It has not to be normalized.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.reflect(new Tetragon.Vector(-2, -1.5));
// vec2.x = -4.68; vec2.y = -1.76;
```

**`Vector rotate(a)`**

Create rotated vector by rotating counterclockwise by `a` degrees.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.rotate(60);
// vec2.x = -1.9641; vec2.y = 4.5981;
```

**`Vector copy()`**

Create copy of vector.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.copy();
// vec2.x = 3; vec2.y = 4;
```
