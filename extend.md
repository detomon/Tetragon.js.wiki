> [Wiki](Home) ▸ Helper Functions ▸ **extend**

## Description

The `extend` function adds keys and values from `obj2` and optionally following objects to `obj1`.

`Object extend(Object obj1, Object obj2, ...)`

```js
var options = {
	length: 14.6,
};

options = Tetragon.extend({
	scale: 0.1,
	length: 12.5,
}, options);

// options.scale = 0.1;
// options.length = 14.6;
```
