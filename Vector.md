> [Wiki](Home) ▸ Base Classes ▸ **Vector**

## Description

The `Vector` class is a container for a 2-component vector with coordinates `x` and `y`.

## Constructor

The parameters `x` and `y` are optional. If not given, their values default to 0.

```js
var vec = new Tetragon.Vector(x, y);
```

## Properties

**`Number length`**

Get magnitude.

```js
var vec = new Tetragon.Vector(3, 4);
var len = vec.length;
// len = 5;
```

**`Number lengthSquared`**

Get squared magnitude.

```js
var vec = new Tetragon.Vector(3, 4);
var len = vec.lengthSquared;
// len = 25;
```

**`Vector negated`**

Get a new vector with negated components.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.negated;
// vec2.x = -3; vec2.y = -4;
```

**`Number rotation`**

Get rotation in degrees.

```js
var vec = new Tetragon.Vector(-3, 4);
var a = vec.rotation;
// a = 126.86989764584402;
```

**`Vector integ`**

Get vector with its components rounded down to integer values.

```js
var vec = new Tetragon.Vector(-3.2, 6.8);
var vec2 = vec.integ;
// vec2.x = -4; vec2.y = 6;
```

## Methods

**`Vector add(Vector/Number val)`**

Creates a new vector by adding the components of `val` if `val` is a `Vector`, or by adding `val` to each component if `val` is a `Number`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.add(new Tetragonal.Vector(6, 7));
// vec2.x = 9; vec2.y = 11;
```

**`Vector sub(Vector/Number val)`**

Creates a new vector by subtracting the components of `val` if `val` is a `Vector`, or by subtracting `val` to each component if `val` is a `Number`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.sub(new Tetragonal.Vector(6, 7));
// vec2.x = -3; vec2.y = -3;
```

**`Vector mult(Vector/Number  val)`**

Creates a new vector by multiplying component-wise by `val` if `val` is a `Vector`, or by multiplying the components with `val` if `val` is a `Number`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.mult(2);
// vec2.x = 6; vec2.y = 8;
```

**`Vector div(Vector/Number  val)`**

Creates a new vector by dividing component-wise by `val` if `val` is a `Vector`, or by dividing the components by `val` if `val` is a `Number`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.div(2);
// vec2.x = 1.5; vec2.y = 2;
```

**`Vector normalize([Number magnitude])`**

Creates normalized vector. If `magnitude ` is omitted, the magnitude of the resulting vector is `1` otherwise `magnitude`.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.normalize();
// vec2.x = 0.6; vec2.y = 0.8;
```

**`Vector dot(Vector vec)`**

Gets dot product of vector and `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
var dot = vec.dot(new Tetragon.Vector(-2, 5));
// dot = 14;
```

**`Vector rotate(Number a)`**

Creates rotated vector by rotating counterclockwise by `a` degrees.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.rotate(60);
// vec2.x = -1.9641; vec2.y = 4.5981;
```

**`Vector reflect(Vector wall)`**

Creates resulting vector when reflecting at `wall`, which is a vector pointing away from the wall. It has not to be normalized.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.reflect(new Tetragon.Vector(-2, -1.5));
// vec2.x = -4.68; vec2.y = -1.76;
```

**`Vector inc(Vector vec)`**

Increment component-wise by `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
vec.inc(new Tetragonal.Vector(6, 7));
// vec.x = 9; vec.y = 11;
```

**`Vector dec(Vector vec)`**

Decrement component-wise by `vec`.

```js
var vec = new Tetragon.Vector(3, 4);
vec.dec(new Tetragonal.Vector(6, 7));
// vec.x = -3; vec.y = -3;
```

**`Vector copy()`**

Creates copy of vector.

```js
var vec = new Tetragon.Vector(3, 4);
var vec2 = vec.copy();
// vec2.x = 3; vec2.y = 4;
```
