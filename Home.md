<p id="wiki-perex">Library for handling images in <a href="https://nette.org">Nette framework</a>.</p>

## Installation
It can be installed via [Composer](https://getcomposer.org):
```bash
composer require hermajan/imagette
```

### Nette
Imagette can be installed to the Nette project as [extension](https://doc.nette.org/en/dependency-injection/extensions).

Add it to your configuration in your `config.neon`:
```neon
extensions:
	imagette: Imagette\DI\ImagetteExtension
```
