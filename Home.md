<i id="wiki-icon">🕹️</i>
<p id="wiki-perex">How to use package.</p>

## ⚙️ Nette Integration
Register the extension in your `common.neon` to enable automatic service registration and Latte macros:
```neon
extensions:
    imagette: Imagette\DI\ImagetteExtension
```

---

## 📚 Documentation Sections

### 🧩 Core Components
*   **[Thumbnails](Thumbnails/Thumbnail)**: Intelligent image resizing, caching, and template-based generation.
*   **[Latte Macro](Thumbnails/Macro)**: Using the `{thumbnail}` tag to automate image delivery in templates.
*   **[Converters](Converters)**: Seamlessly transform images into modern formats like **WebP** and **AVIF**.

### 🔍 Utilities
*   **[OpenGraph Support](OpenGraph/Image)**: Prepare and resize images specifically for social media sharing (1.91:1 ratio).
*   **[Image Validation](Picture)**: Simple helpers to verify file existence and image integrity.
