# Copilot Instructions for PJ22.VIK Portfolio Website

## Project Overview
This is a static single-page portfolio website for Viktor Odiase, built with HTML5, CSS3, and images. No JavaScript, build tools, or frameworks are used.

## Architecture
- **Main file**: [index.html](index.html) - Single HTML document with semantic sections
- **Styling**: [style.css](style.css) - All CSS rules in one file
- **Assets**: [images/](images/) - JPG images for backgrounds and portfolio

## Key Patterns
- **Navigation**: Header nav with anchor links to section IDs (e.g., `#one`, `#abt`, `#Portfolio`, `#Contact`)
- **Sections**: Use `<section>` with IDs for scroll targets
- **Backgrounds**: Full-screen background images via `background-image: url(images/filename.jpg)` with `background-attachment: fixed`
- **Color scheme**: Blue accents (#0072ff, #00e5ff) on black background, gradients for text
- **Effects**: Box shadows and glows on hover (e.g., `box-shadow: 0 0 20px #0ff`)
- **Layout**: Flexbox for nav and contact form, centered content with margins/padding
- **Typography**: Arial/Helvetica base, Times New Roman for headings, gradients on h1

## Conventions
- Image references: Always `images/filename.jpg` (no subfolders)
- Class naming: Descriptive like `.Hod`, `.stb`, `.phil` - keep consistent
- Form: Basic contact form with labels, inputs, textarea - no backend
- Footer: Copyright and contact info at bottom

## Workflows
- Edit content in [index.html](index.html)
- Style changes in [style.css](style.css)
- Add images to [images/](images/) and reference in CSS/HTML
- Test by opening [index.html](index.html) in browser
- No build step required