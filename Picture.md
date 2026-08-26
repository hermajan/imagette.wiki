<i id="wiki-icon">🖼️</i>
<p id="wiki-perex">Class for image and file existence and validity checking.</p>

The `Imagette\Picture` class provides simple static methods for checking if a file exists and if it can be opened as an image.

## Methods
### `exists(string $filename): bool`
Checks if the given file exists and is a regular file.
```php
use Imagette\Picture;

if (Picture::exists('path/to/image.jpg')) {
    // file exists and is a regular file
}
```

### `isValid(string $filename): bool`
Determines if the given file is valid by checking its existence and verifying it can be processed as an image using `Nette\Utils\Image`.
```php
use Imagette\Picture;

if (Picture::isValid('path/to/image.jpg')) {
    // file exists and can be processed as an image
}
```
