# Static Website with TailwindCSS

A single-page static website built with TailwindCSS v4, optimized for Netlify deployment.

## Getting Started

### Development

```bash
# Install dependencies
npm install

# Build CSS (production)
npm run build

# Watch for changes (development)
npm run dev
```

### Project Structure

```
.
├── index.html          # Main HTML file
├── src/
│   └── input.css      # TailwindCSS source file
├── dist/
│   └── output.css     # Generated CSS (created by build)
├── images/            # Image assets
├── robots.txt         # SEO robots file
├── netlify.toml       # Netlify configuration
└── tailwind.config.js # TailwindCSS configuration
```

## Deployment

This site is configured for Netlify deployment:

1. Connect your repository to Netlify
2. Build command: `npm run build`
3. Publish directory: `.` (root)

The build process will:
- Compile TailwindCSS from `src/input.css` to `dist/output.css`
- Minify the output for production

## SEO & Accessibility

The site includes:
- Comprehensive meta tags (Open Graph, Twitter)
- Skip-to-content link for screen readers
- Semantic HTML5 elements
- robots.txt for search engine crawling
- Security headers configured in netlify.toml

## Customization

Update the following in `index.html`:
- Site title and meta descriptions
- Open Graph and Twitter card information
- Domain URLs
- Content (wordmark, images, text)

Place your images in the `/images` directory and update the `src` attribute accordingly.
