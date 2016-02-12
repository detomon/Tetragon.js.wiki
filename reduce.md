> [Wiki](Home) ▸ Helper Functions ▸ **reduce**

## Description

`reduce` is a simple function borrowed from Haskells [fold](https://wiki.haskell.org/Fold). It is used to build a return value from a list. The function takes an array `list` as first argument, a starting value `startValue` and a `callback`, which is used to process the array elements.

```js
Tetragon.reduce(list, startValue, callback);
```

The function iterates over the list. For the first element, the first argument is the starting value. For all following elements, the first argument becomes the previous return value of the callback. The seconds argument is the list element itself. If the list is empty, the starting value is returned.

## Examples

Sum up all elements:

```js
var list = [1, 2, 3, 4, 5];

var sum = Tetragon.reduce(list, 0, function (value, item) {
	return value + item;
});
```

Get maximum length of strings:

```js
var list = ['test', 'string', '', 'element'];

var maxLength = Tetragon.reduce(list, 0, function (length, string) {
	return Math.max(length, string.length);
});
```