> [Wiki](Home) ▸ **Rect**

## Description

The `Rect` class specifies a rectangle with position `pos` and size `size`.

## Constructor

The parameters `pos` and `size` are optional. If not given, their values default to an empty vector. `pos` and `size` are copied. The behaviour is undefined if `size` has negative values.

```js
var rect = new Tetragon.Rect(pos, size);
```

## Properties

**`Vector pos`**

The rectangle position.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var pos = rect.pos;
// pos.x = 7; pos.y = 8;
```

**`Vector size`**

The rectangle size.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var size = rect.size;
// size.x = 2; size.y = 4;
```

**`Vector maxPos`**

The rectangle end. When setting to a new value, this will also move `pos`.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var maxPos = rect.maxPos;
// maxPos.x = 9; maxPos.y = 12;
```

**`Vector center`**

The rectangle center. When setting to a new value, this will also move `pos`.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var center = rect.center;
// center.x = 4.5; center.y = 6;
```

## Methods

**`bool containsPoint(Vector point)`**

Checks if a point `point` is inside the rectangle.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(5, 6)
);
var contains = rect.containsPoint(new Tetragon.Vector(9, 10));
// contains == true;
```

**`bool containsRect(Rect rect)`**

Checks if another rectangle `rect` is completely covered.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(5, 6)
);
var rect2 = new Tetragon.Rect(
	new Tetragon.Vector(8, 9),
	new Tetragon.Vector(3, 4)
);
var contains = rect.containsRect(rect2);
// contains == true;
```

**`bool intersectsWithRect(Rect rect)`**

Checks if another rectangle `rect` is intersecting.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var rect2 = new Tetragon.Rect(
	new Tetragon.Vector(-9, 8),
	new Tetragon.Vector(40, 17)
);
var intersects = rect.intersectsWithRect(rect2);
// intersects == true;
```

**`extend(Vector/Rect value)`**

Extends the rectangle by covering the new point or rectangle.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
rect.extend(new Tetragon.Vector(11, 10));
// rect.pos.x = 7; rect.pos.y = 8; 
// rect.size.x = 4; rect.size.y = 4;
```

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
rect.extend(new Tetragon.Rect(
	new Tetragon.Vector(-2, -4),
	new Tetragon.Vector(5, 7)
));
// rect.pos.x = -2; rect.pos.y = -4; 
// rect.size.x = 11; rect.size.y = 16;
```

**`Rect copy()`**

Creates copy of rectangle.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var rect2 = rect.copy();
// rect2.pos.x = 7; rect2.pos.y = 8; 
// rect2.size.x = 2; rect2.size.y = 4;
```
