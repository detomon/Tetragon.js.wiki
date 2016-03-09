> [Wiki](Home) ▸ Helper Functions ▸ **loadImages**

## Description

The `loadImages` function loads a list of named images.

```js
var images = {
	background: 'img/background.jpg',
	sprites: 'img/sprites.png',
	cursor: 'img/cursor.png',
};

Tetragon.loadImages(images, {
	done: function (loadedImages) {
		// Called when all images loaded sucessfully.
		//
		// `loadedImages` contains the original keys from `images`
		// with the corresponding image elements as values
		//
		// loadedImages.background = <img>
		// loadedImages.sprites = <img>
		// loadedImages.cursor = <img>
	},
	error: function (loadedImages) {
		// Called instead of `done` when loading errors occured.
		//
		// `loadedImages` contains the original keys from `images`
		// with the corresponding image elements as values.
		// If the image was not loaded the value is `undefined`.
	},
	load: function (key, image) {
		// Called when an image is sucessfully loaded.
		//
		// `key` is the key from `images`.
		// `image` is the loaded image element <img>.
	},
	fail: function (key, src) {
		// Called when an image failed to load.
		//
		// `key` is the key from `images`.
		// `src` is the corresponding path.
	},
})
```
