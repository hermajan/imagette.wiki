<p id="wiki-perex">Class which creates image thumbnails.</p>

## Creating a thumbnail
The `create()` method returns the relative path to the generated thumbnail.
```php
use Imagette\Thumbnails\Thumbnail;

// Using a template
$path = Thumbnail::create('product', 'image.jpg');

// Manual parameters: path, filename, width, height, flags, quality, formats
$path = Thumbnail::create('upload/images/', 'photo.jpg', 800, 600);
```

## Cleaning thumbnails
To remove all generated thumbnails from the thumbnail folder (excluding `.gitkeep`):
```php
Thumbnail::clean();
```

## Pre-generating thumbnails
To generate thumbnails for all images in all defined templates:
```php
Thumbnail::generate();
```

## Configuration

Thumbnails are configured in your `config.neon` under the `imagette` extension:

```neon
imagette:
    thumbnails:
        base: %wwwDir%
        folder: %wwwDir%/temp/thumbs/
        fallback: %wwwDir%/assets/fallback.png
        templates:
            product:
                path: /upload/products/
                width: 400
                height: 300
                flags: [Nette\Utils\Image::EXACT]
                quality: 85
```

