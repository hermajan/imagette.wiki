<i id="wiki-icon">🪄</i>
<p id="wiki-perex">Converting images to some other formats.</p>

They have common methods inherited from `Imagette\Converters\Converter`:
```php
/**
 * Converts image to the specific format.
 * @param string $path Path to file.
 * @param bool $replace True if a converted file should be replaced, false otherwise.
 * @return bool True if the image is converted, false otherwise.
*/
$converter->convert(string $path, bool $replace = false): bool;

/**
 * Converts folder with images to the specific format.
 * @param string $path Path to folder.
 * @param bool $replace True if a converted file should be replaced, false otherwise.
 * @param array $masks Masks where search for files. See <https://doc.nette.org/en/utils/finder#toc-wildcards>.
 */
$converter->convertFolder(string $path, bool $replace = false, array $masks = ["*"]): void;
```

## AvifConverter
Converts image to [AVIF](https://en.wikipedia.org/wiki/AVIF).

**Requirements:**
- PHP 8.1 or higher (uses `imageavif` function).

**Usage:**
```php
$converter = new \Imagette\Converters\AvifConverter();
$converter->convert('path/to/image.jpg');
```

## WebpConverter
Converts image to [WebP](https://en.wikipedia.org/wiki/WebP).

**Implementation Details:**
- It uses `WebPConvert\Convert\Converters\Stack` for high-quality conversion using available system libraries (`cwebp`, `vips`, `imagick`, etc.).
- If the stack conversion fails, it falls back to standard `Nette\Utils\Image` saving.

**Usage:**
```php
$converter = new \Imagette\Converters\WebpConverter();
$converter->convert('path/to/image.jpg');
```
