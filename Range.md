> [Wiki](Home) ▸ Base Classes ▸ **Range**

## Description

The `Range` class specifies a value range beginning at `location` with length `length`.

## Constructor

The parameters `location ` and `length ` are optional. If not given, their values default to 0.

```js
var range = new Tetragon.Range([location, length]);
```

## Properties

**`Number location`**

The range beginning.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var pos = rect.pos;
// pos.x = 7; pos.y = 8;
```

**`Number length`**

The range length

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var size = rect.size;
// size.x = 2; size.y = 4;
```

**`Vector maxPoint`**

The range end.

```js
var rect = new Tetragon.Rect(
	new Tetragon.Vector(7, 8),
	new Tetragon.Vector(2, 4)
);
var maxPos = rect.maxPos;
// maxPos.x = 9; maxPos.y = 12;
```

## Methods

**`bool contains(Number/Rect rect)`**

Checks if a point or range is completely convered by the range.

```js
var rect = new Tetragon.Range(9, 17);
var contains = range.contains(13);
// contains == true;
```

```js
var range = new Tetragon.Range(9, 17);
var range2 = new Tetragon.Range(12, 4);
var contains = range.contains(range2);
// contains == true;
```

**`bool intersects(Range range)`**

Checks if another `range` is partially intersecting.

```js
var range = new Tetragon.Range(9, 17);
var range2 = new Tetragon.Range(15, 6);
var contains = range.intersects(range2);
// intersects == true;
```

**`extend(Number/Range value)`**

Extends the range by covering the new point or range.

```js
var range = new Tetragon.Range(9, 17);
range.extend(4);
// range.location = 4; range.length = 13; 
```

```js
var range = new Tetragon.Range(9, 17);
range.extend(new Tetragon.Range(19, 10));
// range.location = 9; range.length = 20; 
```

**`Range copy()`**

Creates a copy of the range.

```js
var range = new Tetragon.Range(9, 17);
var range2 = range.copy();
// range2.pos.x = 9; range2.pos.y = 17; 
```
