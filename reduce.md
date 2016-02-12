> [Wiki](Home) ▸ Helper Functions ▸ **reduce**

## Description

`reduce` is a simple function borrowed from Haskells [fold](https://wiki.haskell.org/Fold). It is used to build a return value from a list. The function takes an array `list` as first argument, a starting value `startValue` and a callback, which is used to process the array elements.

```js
Tetragon.reduce(list, startValue, callback);
```

## Examples

Summing up all elements:

```js
var list = [1, 2, 3, 4, 5];

var sum = Tetragon.reduce(list, 0, function (a, b) {
	return a + b;
});
```

Get maximum length of strings:

```js
var list = ['test', 'string', '', 'element'];

var maxLength = Tetragon.reduce(list, 0, function (a, b) {
	return Math.max(a, b.length);
});
```