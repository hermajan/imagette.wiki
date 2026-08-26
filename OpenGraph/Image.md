<i id="wiki-icon">🪞</i>
<p id="wiki-perex">Class which converts images for OpenGraph usage.</p>

The `Imagette\OpenGraph\Image` class helps you prepare images for social sharing by resizing them to the recommended OpenGraph aspect ratio (1.91:1) and adding a background if necessary.

## Usage
The `convert()` method resizes the source image and saves it to a destination path. If the source image is missing or invalid, it uses the provided fallback image.

```php
use Imagette\OpenGraph\Image;

$ogImage = new Image();

$source = 'upload/products/phone.jpg';
$destination = 'www/temp/og/phone.jpg';
$fallback = 'www/assets/og-fallback.png';

$path = $ogImage->convert($source, $destination, $fallback);
```

### How it works
- If the **destination file already exists**, it immediately returns the destination path.
- If the **source file exists**, it uses it for conversion.
- If the **source file is missing**, it uses the fallback image.
- **Landscape images**: Resizes the image to fit the 1.91:1 ratio.
- **Portrait/Square images**: Creates a white background rectangle with a 1.91:1 ratio and places the original image in the center.
- Returns the path to the saved image or the fallback path if an error occurs.
