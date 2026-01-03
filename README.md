# Liu AI - Company Website

A modern, responsive company website for Liu AI, showcasing advanced Large Language Model (LLM) research and development.

## Features

- 🎨 Modern, clean design with gradient effects
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth animations and transitions
- 🧭 Smooth scroll navigation
- 📧 Contact form
- 🌐 SEO-friendly structure

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript
- Google Fonts (Inter)

## Project Structure

```
Liu AI/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Deployment to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it `liu-ai-website` (or any name you prefer)
   - Make it public (required for free GitHub Pages)

2. **Upload your files**
   - Click "uploading an existing file"
   - Drag and drop all files (index.html, styles.css, script.js)
   - Commit the changes

3. **Enable GitHub Pages**
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Under "Source", select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

4. **Access your website**
   - Your site will be available at: `https://[your-username].github.io/liu-ai-website/`
   - It may take a few minutes to deploy

### Method 2: Using Git Command Line

1. **Initialize Git repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Create repository on GitHub and push**
   ```bash
   git remote add origin https://github.com/[your-username]/liu-ai-website.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow steps 3-4 from Method 1)

## Customization

### Update Contact Information
Edit the contact section in `index.html`:
```html
<div class="contact-item">
    <div class="contact-icon">📧</div>
    <div>
        <h3>Email</h3>
        <p>your-email@example.com</p>
    </div>
</div>
```

### Change Colors
Modify CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... */
}
```

### Update Company Information
Edit the relevant sections in `index.html` to reflect your company's information.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

© 2024 Liu AI. All rights reserved.

## Contact

For questions or support, please contact: liuzeli0708@icloud.com
