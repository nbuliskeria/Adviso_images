# Adviso Images

This repository serves as a centralized image hosting solution for the Adviso project. It stores images, screenshots, diagrams, and other visual assets that are referenced across various Adviso repositories and documentation.

## Purpose

- Centralized storage for all Adviso-related images
- Provides stable URLs for images used in documentation
- Maintains version control for visual assets
- Organizes images by category and purpose

## Repository Structure

```
Adviso_images/
├── screenshots/     # Application screenshots
├── logos/           # Adviso logos and branding
├── diagrams/        # Architecture and flowchart diagrams
├── icons/           # Icon assets
└── misc/            # Other miscellaneous images
```

## Usage

### Adding Images

1. Place your image in the appropriate directory based on its type
2. Use descriptive, lowercase filenames with hyphens (e.g., `user-dashboard-view.png`)
3. Commit and push your changes
4. Reference the image using the raw GitHub URL

### Referencing Images

To reference images in your Markdown files or documentation:

```markdown
![Alt Text](https://raw.githubusercontent.com/nbuliskeria/Adviso_images/main/screenshots/example-image.png)
```

Or for HTML:

```html
<img src="https://raw.githubusercontent.com/nbuliskeria/Adviso_images/main/logos/adviso-logo.png" alt="Adviso Logo" />
```

## File Naming Conventions

- Use lowercase letters
- Use hyphens to separate words (kebab-case)
- Be descriptive but concise
- Include relevant version numbers if applicable
- Examples:
  - `user-login-screen.png`
  - `adviso-logo-v2.svg`
  - `architecture-diagram-2024.png`

## Supported Formats

- **Raster Images**: PNG, JPG, JPEG, GIF, WebP
- **Vector Images**: SVG
- **Avoid**: BMP, TIFF (use PNG instead for better web compatibility)

## Best Practices

1. **Optimize Images**: Compress images before uploading to reduce file size
2. **Use Appropriate Formats**: 
   - PNG for screenshots and images with transparency
   - JPG for photographs
   - SVG for logos and icons
3. **Resolution**: Use appropriate resolution for the intended use (web vs print)
4. **Avoid Sensitive Data**: Do not include screenshots with personal or sensitive information

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on contributing images to this repository.

## License

Images in this repository are property of the Adviso project. Please refer to individual image metadata for specific licensing information.