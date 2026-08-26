<i id="wiki-icon">👍</i>
<p id="wiki-perex">Class which creates image thumbnails.</p>

The `Imagette\Thumbnails\Thumbnail` class is a static service designed to handle image resizing, caching, and multi-format conversion.

## Creating a thumbnail
The `create()` method generates a thumbnail and returns the **relative path** from the defined `base` directory. If the thumbnail already exists and the source file has not changed, it returns the existing path.

```php
use Imagette\Thumbnails\Thumbnail;

// 1. Using a template defined in configuration
$path = Thumbnail::create('product', 'image.jpg');

// 2. Manual parameters: path, filename, width, height, flags, quality, formats
$path = Thumbnail::create('upload/images/', 'photo.jpg', 800, 600);
```

**Method signature:**
```php
public static function create(
    string $path, 
    ?string $filename = null, 
    ?int $width = null, 
    ?int $height = null, 
    array $flags = [], 
    ?int $quality = null, 
    array $formats = []
): string
```

## Cleaning thumbnails
Removes all generated thumbnails from the thumbnail folder (respects `.gitkeep`). Returns an array of paths of deleted files.
```php
$deletedFiles = Thumbnail::clean();
```

## Pre-generating thumbnails
Generates thumbnails for all images in all defined templates. This is useful for warming up the cache.
```php
Thumbnail::generate();
```

## Helper Methods

### `getPath(string $path): string`
Returns the source path associated with a template name. If the provided string is not a template name, it returns the string itself.
```php
// If template 'product' has path 'www/upload/products/'
$path = Thumbnail::getPath('product'); // returns 'www/upload/products/'
```

## Configuration

Thumbnails are configured in your `config.neon` under the `imagette` extension.

### Global Parameters
- `base`: The base directory of your project (usually `%wwwDir%/../`).
- `folder`: Absolute path where thumbnails will be stored.
- `fallback`: Path to an image used if the source file is missing.
- `flags`: Default `Nette\Utils\Image` flags for resizing (defaults to `[Image::SHRINK_ONLY]`).
- `formats`: Additional formats to generate (e.g., `[Image::WEBP, Image::AVIF]`).

### Template Parameters
Each template can override global settings:
- `path`: Path to source images relative to `base`.
- `width` / `height`: Dimensions.
- `flags`: Override default flags.
- `quality`: JPEG/WebP/AVIF quality (0-100).

```neon
imagette:
    thumbnails:
        base: %wwwDir%/..
        folder: %wwwDir%/temp/thumbs/
        fallback: %wwwDir%/assets/fallback.png
        templates:
            product:
                path: www/upload/products/
                width: 400
                height: 300
                flags: [Nette\Utils\Image::EXACT]
                quality: 85
```

