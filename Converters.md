<p id="wiki-perex">They are used for converting images to some other formats.</p>

They have common methods:
```php
// $converter is an instance of Imagette/Converters/Converter. It is one of the converters below.

/**
 * Converts folder with images to some format.
 * @param string $path Path to file.
 * @param bool $replace True if a converted file should be replaced, false otherwise.
 * @param array $masks Masks where search for files. See <https://doc.nette.org/en/utils/finder#toc-wildcards>.
*/
$converter->convert($path, $replace);

/**
 * Converts folder with images to some format.
 * @param string $path Path to file.
 * @param bool $replace True if a converted file should be replaced, false otherwise.
 * @param array $masks Masks where search for files. See <https://doc.nette.org/en/utils/finder#toc-wildcards>.
 */
$converter->convertFolder($path, $replace, $masks);
```

## AvifConverter
Converts image to [AVIF](https://en.wikipedia.org/wiki/AVIF). Because of [function imageavif](https://www.php.net/manual/en/function.imageavif.php) it is available from PHP 8.1.

Use it like this:
```php
$converter = new \Imagette\Converters\AvifConverter();
```

## WebpConverter
Converts image to [WebP](https://en.wikipedia.org/wiki/WebP).

Use it like this:
```php
$converter = new \Imagette\Converters\WebpConverter();
```
