# FoodEra - Responsive Food Landing Page

A modern, responsive landing page template for food-related businesses, built with HTML5, CSS3, and JavaScript.

## Project Structure

```
foodera/
├── css/                 # Stylesheets
│   ├── bootstrap.min.css
│   ├── style.css        # Main styles
│   └── ilmosys-icon.css
├── js/                  # JavaScript files
│   ├── main.js          # Main JavaScript logic
│   ├── jquery.js
│   ├── bootstrap.min.js
│   └── vendors/         # Third-party libraries
├── images/              # Project images
│   ├── bg/
│   ├── foods/
│   ├── features/
│   ├── parallax/
│   ├── social/
│   ├── testimonials/
│   └── icons/
├── fonts/               # Custom fonts
├── vendor/              # External vendor files (Font Awesome, etc.)
└── index.html           # Main HTML file
```

## Features

- Responsive design (works on mobile, tablet, desktop)
- Smooth scrolling navigation
- Bootstrap framework for layout
- Font Awesome icons
- Slick carousel for testimonials
- Swipebox lightbox gallery
- jQuery animations and effects
- Cross-browser compatibility

## Setup Instructions

### Option 1: Local Development (Simple HTTP Server)

1. Navigate to the project directory:
   ```bash
   cd demo.tutsflow.com/foodera
   ```

2. Start a local HTTP server:
   - **Python 3:**
     ```bash
     python -m http.server 8000
     ```
   - **Python 2:**
     ```bash
     python -m SimpleHTTPServer 8000
     ```
   - **Node.js (using http-server):**
     ```bash
     npx http-server
     ```

3. Open your browser and navigate to:
   ```
   http://localhost:8000
   ```

### Option 2: Using VS Code Live Server

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html` and select "Open with Live Server"
3. The project will open automatically in your default browser

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Styling and animations
- **JavaScript (jQuery)** - Interactive features
- **Bootstrap 3** - Responsive grid system
- **Font Awesome** - Icon library
- **Slick** - Carousel/slider functionality
- **Swipebox** - Lightbox gallery
- **jQuery Easing** - Smooth animations

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- IE 9+ (with polyfills)

## Files and Dependencies

All required dependencies are included in the project:
- Bootstrap CSS/JS
- jQuery
- Font Awesome
- Custom icon fonts
- jQuery plugins

## GitHub Repository

Repository: https://github.com/mohanbaragi009/FoodEra.git

## License

This project is part of the FoodEra theme collection.

## Notes

- No build process required - this is a static website
- All assets are self-contained within the project
- Images and fonts are included
- Ready to deploy to any web hosting service

## Deployment

To deploy this project:

1. Upload the entire `foodera` folder to your web hosting service
2. Ensure the server is configured to serve static files
3. Access via your domain URL

## Troubleshooting

### Common Issues

**Images not loading:**
- Check file paths in HTML/CSS (should be relative paths)
- Ensure image files exist in the `images/` directory

**Styles not applying:**
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
- Check that CSS files are in the correct location

**JavaScript not working:**
- Ensure jQuery is loaded before other jQuery plugins
- Check browser console for errors (F12)
- Verify JavaScript file paths

---

For more information or support, visit the repository or check the HTML source code comments.
