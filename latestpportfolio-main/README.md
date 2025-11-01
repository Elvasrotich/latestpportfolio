# Elvas Kipkoech - Portfolio

A modern, responsive portfolio website showcasing full-stack development skills with smooth animations and interactive elements.

## Features

- **Responsive Design**: Optimized for all devices
- **Dark/Light Theme Toggle**: User preference persistence
- **Smooth Animations**: AOS (Animate On Scroll) integration
- **Interactive Elements**: Custom cursor, particle effects, 3D card hovers
- **Contact Form**: Functional email sending via EmailJS
- **CV Download**: Professional CV template with print-optimized styling
- **Performance Optimized**: Critical CSS inlining and async loading

## Setup Instructions

### 1. EmailJS Configuration (Required for Contact Form)

The contact form uses EmailJS to send emails without a backend server. Follow the detailed guide in `EMAIL_SETUP.md` or these quick steps:

#### Quick Setup:
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Create an email service (Gmail) and template
4. Update `script.js` with your Service ID, Template ID, and Public Key
5. Test the form - emails will arrive in your Gmail inbox

#### Detailed Setup:
See `EMAIL_SETUP.md` for comprehensive instructions with screenshots and troubleshooting.

### 2. Running the Project

#### Option 1: Local Development
```bash
# Open index.html in your browser
# Or use a local server for better development experience
python -m http.server 8000
# Then visit http://localhost:8000
```

#### Option 2: Using VS Code Live Server
1. Install the "Live Server" extension
2. Right-click `index.html` and select "Open with Live Server"

### 3. File Structure

```
latestpportfolio-main/
├── portfolio.html          # Main portfolio file (colorful design + email)
├── test_email.html         # Test form for EmailJS setup
├── script.js               # JavaScript functionality
├── critical.css            # Critical CSS (above the fold)
├── non-critical.css        # Non-critical CSS (below the fold)
├── EMAIL_SETUP.md          # Detailed EmailJS setup guide
├── Elvas.jpg               # Profile image
├── Elvascv.pdf             # Your actual CV for download
├── package.json            # Dependencies
└── README.md               # This file
```

## Performance Optimizations

### CSS Loading Strategy
- **Critical CSS**: Inlined in `<head>` for immediate rendering
- **Non-critical CSS**: Loaded asynchronously after page load
- **Font Loading**: Optimized with `font-display: swap`

### JavaScript Optimizations
- **Deferred Loading**: Scripts loaded at end of `<body>`
- **EmailJS**: Client-side email sending (no backend required)

## Customization

### Colors and Themes
Edit CSS custom properties in `critical.css`:
```css
:root {
    --primary-color: #00ff88;
    --secondary-color: #00d4ff;
    --accent-color: #ff0080;
    /* ... */
}
```

### Content Updates
- Update personal information in `portfolio.html`
- Modify skills and projects sections
- Change contact information

### Adding New Sections
1. Add HTML structure in `portfolio.html`
2. Add corresponding CSS in `non-critical.css`
3. Update navigation menu if needed

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

## Dependencies

- **EmailJS**: Client-side email sending
- **Font Awesome**: Icons
- **AOS**: Scroll animations
- **Google Fonts**: Typography (Fira Code)

## Troubleshooting

### Contact Form Not Working
1. Check browser console for errors
2. Verify EmailJS credentials are correct
3. Ensure email service is properly configured
4. Check spam folder for test emails

### Styles Not Loading
1. Check file paths are correct
2. Ensure `non-critical.css` is in the same directory
3. Clear browser cache

### Performance Issues
1. Minimize image sizes
2. Consider using a CDN for assets
3. Enable gzip compression on your server

### Styles Not Loading
1. Check file paths are correct
2. Ensure `non-critical.css` is in the same directory
3. Clear browser cache

### Performance Issues
1. Minimize image sizes
2. Consider using a CDN for assets
3. Enable gzip compression on your server

## Deployment

### GitHub Pages
1. Push to GitHub repository
2. Go to Settings → Pages
3. Select main branch as source
4. Your site will be live at `https://username.github.io/repository-name`

### Netlify/Vercel
1. Connect your repository
2. Deploy automatically
3. Custom domain support available

## License

This project is open source and available under the [MIT License](LICENSE).

## Contact

Elvas Kipkoech
- Email: elvasrotichkipkoech@gmail.com
- LinkedIn: [linkedin.com/in/elvasrotich](https://linkedin.com/in/elvasrotich)
- GitHub: [github.com/elvasrotich](https://github.com/elvasrotich)
