# Contributing to Adviso Images

Thank you for contributing to the Adviso Images repository! This guide will help you add images properly.

## Table of Contents

- [Before You Contribute](#before-you-contribute)
- [How to Add Images](#how-to-add-images)
- [Image Guidelines](#image-guidelines)
- [Directory Structure](#directory-structure)
- [Pull Request Process](#pull-request-process)

## Before You Contribute

1. **Check for Duplicates**: Before adding a new image, check if a similar image already exists
2. **Ensure Quality**: Make sure your image is clear, properly sized, and optimized
3. **Remove Sensitive Data**: Verify that the image doesn't contain any sensitive, personal, or confidential information

## How to Add Images

### Step 1: Choose the Right Directory

Select the appropriate directory based on your image type:

- **screenshots/**: Application screenshots, UI captures
- **logos/**: Company logos, branding materials
- **diagrams/**: Architecture diagrams, flowcharts, technical diagrams
- **icons/**: Icon files, small graphical elements
- **misc/**: Any images that don't fit the above categories

### Step 2: Name Your File

Follow these naming conventions:

- Use lowercase letters only
- Use hyphens to separate words (kebab-case)
- Be descriptive but concise
- Include version numbers if applicable (e.g., `-v2`, `-v3`)
- Use appropriate file extensions

**Good Examples:**
- `user-dashboard-overview.png`
- `adviso-logo-primary.svg`
- `database-schema-diagram.png`
- `settings-icon-active.png`

**Bad Examples:**
- `Screenshot 2024.png` (not descriptive)
- `IMG_1234.jpg` (not descriptive)
- `User Dashboard Overview.png` (uses spaces)
- `LOGO.PNG` (uses uppercase)

### Step 3: Optimize Your Image

Before uploading, optimize your image:

- **PNG**: Use tools like TinyPNG or pngquant
- **JPG**: Use quality setting of 80-85%
- **SVG**: Minify and remove unnecessary metadata
- **WebP**: Consider for modern web use

**Recommended Tools:**
- [TinyPNG](https://tinypng.com/) - PNG/JPG compression
- [SVGOMG](https://jakearchibald.github.io/svgomg/) - SVG optimization
- [Squoosh](https://squoosh.app/) - Universal image optimizer

### Step 4: Add Your Image

1. Fork the repository (if not a direct contributor)
2. Clone your fork locally
3. Add your image to the appropriate directory
4. Commit with a clear message: `Add [description] to [directory]`
5. Push your changes
6. Create a pull request

## Image Guidelines

### File Formats

| Format | Use Case | When to Use |
|--------|----------|-------------|
| PNG | Screenshots, images with transparency | Sharp edges, text, transparency needed |
| JPG | Photographs, complex images | Photos without transparency |
| SVG | Logos, icons, diagrams | Scalable graphics, logos |
| GIF | Simple animations | Small animated graphics |
| WebP | Modern web images | When browser support allows |

### File Size Recommendations

- **Screenshots**: < 500 KB
- **Logos**: < 100 KB
- **Icons**: < 50 KB
- **Diagrams**: < 300 KB
- **Photos**: < 1 MB

### Resolution Guidelines

- **Web screenshots**: 1920x1080 or actual viewport size
- **Logos**: Original vector (SVG) or high-res PNG
- **Icons**: 24x24, 32x32, 64x64, or as needed
- **Diagrams**: High enough to be readable (typically 1200px+ width)

### Image Quality Checklist

- [ ] Image is properly cropped
- [ ] No sensitive information visible
- [ ] Optimized file size
- [ ] Clear and readable
- [ ] Appropriate format chosen
- [ ] Properly named following conventions
- [ ] Placed in correct directory

## Directory Structure

Maintain this structure when adding new images:

```
Adviso_images/
├── screenshots/
│   └── [descriptive-name].png
├── logos/
│   └── [brand-name-variant].svg
├── diagrams/
│   └── [diagram-type-name].png
├── icons/
│   └── [icon-name-state].svg
└── misc/
    └── [descriptive-name].png
```

## Pull Request Process

1. **Create a Branch**: Use a descriptive branch name
   - `add-dashboard-screenshot`
   - `update-logo-files`
   - `add-architecture-diagram`

2. **Commit Message Format**:
   ```
   Add [image-type] for [purpose]
   
   - Added: [filename]
   - Location: [directory]
   - Purpose: [brief description]
   ```

3. **Pull Request Description**:
   - List all images added/modified
   - Explain the purpose of each image
   - Mention where these images will be used
   - Include image preview in PR description

4. **Review Process**:
   - Wait for maintainer review
   - Address any feedback
   - Ensure CI checks pass (if applicable)

## Questions?

If you have questions about contributing, please:
- Check existing issues for similar questions
- Open a new issue with your question
- Contact the repository maintainers

Thank you for helping maintain organized, high-quality image assets for the Adviso project!
