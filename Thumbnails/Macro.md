<i id="wiki-icon">☕</i>
<p id="wiki-perex">Macro for template engine <a href="https://latte.nette.org/">Latte</a> which can create thumbnail images.</p>

## Installation
### Nette
If you use [Nette](https://nette.org/), add the extension to your `common.neon`. It automatically registers the `Thumbnail` service and the Latte macro.

```neon
extensions:
    imagette: Imagette\DI\ImagetteExtension

imagette:
    thumbnails:
        base: "%wwwDir%/../"
        folder: "%wwwDir%/thumbnails/"
        fallback: "%wwwDir%/images/no-image.png"
        # Optional: default flags for all thumbnails
        flags: [Nette\Utils\Image::SHRINK_ONLY]
        # Optional: auto-convert all thumbnails to these formats
        formats: [Nette\Utils\Image::WEBP]

        templates:
            blog:
                path: "www/images/blog/"
                height: 250
                quality: 80
```

### Latte (Standalone)
If you use only [Latte](https://latte.nette.org/), install the macro manually:
```php
$latte = new Latte\Engine;
$latte->onCompile[] = function(\Latte\Engine $engine) {
    \Imagette\Thumbnails\ThumbnailMacro::install($engine->getCompiler());
};
```

## Usage
In Latte templates, use the `{thumbnail}` tag. It accepts the same arguments as `Thumbnail::create()`.

### Using with `<picture>` element
This is the recommended way to use multi-format thumbnails:

```latte
<picture>
    {* Automatically appends .webp extension if configured in formats *}
    <source srcset="{thumbnail 'blog', 'image.jpg'}.webp" type="image/webp">
    <img src="{thumbnail 'blog', 'image.jpg'}" alt="Blog image">
</picture>
```

### Direct path usage
If you don't want to use templates, you can pass the path directly:

```latte
<img src="{thumbnail 'www/images/gallery/', $item->image, 800, 600}">
```
