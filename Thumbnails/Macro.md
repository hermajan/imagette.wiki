<p id="wiki-perex">Macro for template engine <a href="https://latte.nette.org/">Latte</a> which can create thumbnail images.</p>

## Installation
### Nette
* If you use [Nette](https://nette.org/), add to `config.neon` this:
```neon
extensions:
	imagette: Imagette\DI\ImagetteExtension
```

Then setup parameters in your `config.neon`:
```neon
imagette:
	thumbnails:
		base: "%wwwDir%/../" # base path of your project folder
		folder: "%wwwDir%/thumbnails/" # path to the folder where will be thumbnails created
		fallback: "%wwwDir%/images/no-image.png" # fallback image when thumbnail cannot be created
		flags: [Nette\Utils\Image::FIT] # optional custom flags (https://doc.nette.org/en/utils/images#toc-image-resize) for all resized images
		formats: [Nette\Utils\Image::WEBP] # optional other formats (https://doc.nette.org/en/utils/images#toc-creating-an-image) to which thumbnails will be also created

		templates: # optional section with templates for configuring common thumbnails. There can be more teplates, 'blog' is just example of one.
			blog: # name of the example section
				path: "www/images/blog/" # path to the image files from 'base'
				width: null # thumbnail width. If is null then width is not changed.
				height: 250 # thumbnail height. If is null then width is not changed.
				flags: [] # optional custom flags for images in this section
				quality: 80 # quality of thumbnail
```

Minimal recomended configuration:
```neon
imagette:
	thumbnails:
		base: "%wwwDir%/../"
		folder: "%wwwDir%/thumbnails/"
		fallback: "%wwwDir%/images/no-image.png"
		formats: [Nette\Utils\Image::WEBP]
```

### Latte
If you use only [Latte](https://latte.nette.org/), install it like this:
```php
<?php
$latte = new Latte\Engine;
$latte->onCompile[] = function(\Latte\Engine $engine) {
	\Imagette\Thumbnails\ThumbnailMacro::install($engine->getCompiler());
};
```

## Usage
In Latte you can use it with [tag](https://latte.nette.org/en/tags) `thumbnail`. With minimal recommended configuration you can use it for [picture elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture):
```latte
<picture>
	<source srcset="{thumbnail 'www/images', 'image.jpg'}.webp" type="image/webp">
	<img src="{thumbnail 'www/images', 'image.jpg'}" alt="Blog image" class="img-responsive" loading="lazy">
</picture>
```

Or for example with blog template:
```latte
<picture>
	<source srcset="{thumbnail 'blog', 'image.jpg'}.webp" type="image/webp">
	<img src="{thumbnail 'blog', 'image.jpg'}" alt="Blog image" class="img-responsive" loading="lazy">
</picture>
```
