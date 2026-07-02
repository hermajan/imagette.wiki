<p id="wiki-perex">🖼️ Library for handling images, generating thumbnails, and format conversion in the <a href="https://nette.org">Nette Framework</a>.</p>

Welcome to the **Imagette** documentation. This library provides a robust set of tools to simplify image management in your PHP applications.

## 🚀 Installation

Install the package via [Composer](https://getcomposer.org):
```bash
composer require hermajan/imagette
```

### ⚙️ Nette Integration
Register the extension in your `common.neon` to enable automatic service registration and Latte macros:
```neon
extensions:
    imagette: Imagette\DI\ImagetteExtension
```

---

## 📚 Documentation Sections

### 🛠️ Core Components
*   **[Thumbnails](Thumbnails/Thumbnail)**: Intelligent image resizing, caching, and template-based generation.
*   **[Latte Macro](Thumbnails/Macro)**: Using the `{thumbnail}` tag to automate image delivery in templates.
*   **[Converters](Converters)**: Seamlessly transform images into modern formats like **WebP** and **AVIF**.

### 🔍 Utilities
*   **[OpenGraph Support](OpenGraph/Image)**: Prepare and resize images specifically for social media sharing (1.91:1 ratio).
*   **[Image Validation](Picture)**: Simple helpers to verify file existence and image integrity.

---

## 🌟 Key Features
- **Smart Caching**: Thumbnails are generated once and served instantly.
- **Modern Formats**: Built-in support for next-gen formats to improve site performance.
- **Easy Integration**: First-class support for Nette DI and Latte.
- **Fallbacks**: Gracefully handle missing images with configurable fallback assets.
