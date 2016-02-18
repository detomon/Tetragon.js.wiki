> [Wiki](Home) ▸ Helper Functions ▸ **loadImages**

## Description

`loadImages` loads a list of named images.

```js
var images = {
	background: 'img/background.jpg',
	sprites: 'img/sprites.png',
	cursor: 'img/cursor.png',
};

Tetragon.loadImages(images, {
	done: function (loadedImages) {
		// called when all images loaded sucessfully

		// `loadedImages` contains the original keys from `images`
		// with the corresponding image elements as values

		// loadedImages.background = <img>
		// loadedImages.sprites = <img>
		// loadedImages.cursor = <img>
	},
	error: function (loadedImages) {
		// called instead when loading errors occured

		// `loadedImages` contains the original keys from `images`
		// with the corresponding image elements as values
		// If the image was not loaded the value is `undefined`
	},
	load: function (key, image) {
		// called when an image is sucessfully loaded

		// `key` is the key from `images`
		// `image` is the loaded image element <img>
	},
	fail: function (key, src) {
		// called when an image failed to load
	
		// `key` is the key from `images`
		// `src` is the corresponding path
	},
})
```
