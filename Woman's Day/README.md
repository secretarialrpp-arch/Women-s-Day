# Women's Day Celebration Website

A modern, elegant website for RPP Infra Projects Limited's Women's Day celebration event.

## Project Structure

```
Womans-Day/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles and animations
├── js/
│   └── main.js         # JavaScript functionality
├── assets/
│   └── images/         # Image assets folder
├── SPEC.md             # Project specification
└── README.md           # This file
```

## How to Run the Website

### Option 1: Open Directly in Browser
1. Navigate to the project folder
2. Double-click `index.html`
3. The website will open in your default browser

### Option 2: Using VS Code Live Server
1. Open the project folder in VS Code
2. Install the "Live Server" extension
3. Right-click on `index.html`
4. Select "Open with Live Server"

### Option 3: Using Python HTTP Server
1. Open terminal in the project folder
2. Run: `python -m http.server 8000`
3. Open browser and go to `http://localhost:8000`

### Option 4: Using Node.js http-server
1. Install http-server: `npm install -g http-server`
2. Run: `http-server`
3. Open the displayed URL in your browser

## Features

- **Smooth Scrolling** - Navigation links smoothly scroll to sections
- **Scroll Animations** - Elements animate in as they enter the viewport
- **Timeline Animation** - Event schedule animates on scroll
- **Quotes Carousel** - Auto-rotating inspirational quotes (5s interval)
- **Lightbox Gallery** - Click images to view full size
- **Mobile Navigation** - Hamburger menu for mobile devices
- **Responsive Design** - Works on desktop, tablet, and mobile

## Sections

1. **Hero** - Welcome section with animated background
2. **Event Timeline** - Program schedule with icons
3. **Heroines** - Inspiring women (Mother Teresa, Kalpana Chawla, Indra Nooyi, Sudha Murthy)
4. **Women of RPP** - Employee recognition grid
5. **Quotes** - Rotating empowerment quotes
6. **Gallery** - Event photo gallery with lightbox
7. **Appreciation** - Thank you message
8. **Footer** - Company branding and copyright

## Adding Event Photos

### To replace placeholder images:

1. **Heroines Section** - Replace images in the `heroines-grid` section:
   - Find `<img>` tags with `alt="Mother Teresa"`, etc.
   - Replace the `src` with your image path

2. **Women of RPP Section** - Update employee photos:
   - Find `<img>` tags in the `team-grid`
   - Replace `src` with actual employee photos (recommended: 300x300px)

3. **Event Gallery** - Add your event photos:
   - Find gallery items with `<img>` tags
   - Replace `src` with your event photos
   - For best results, use images around 400x300px

### Recommended Image Specifications:

- **Format**: JPG or PNG
- **Hero Images**: 1920x1080px (background), 400x400px (profile)
- **Team/Employee Photos**: 300x300px (square)
- **Gallery Images**: 400x300px (landscape)
- **Quality**: 80-85% for web optimization

### Adding More Gallery Images:

1. Add a new `.gallery-item` div in the gallery grid:
```html
<div class="gallery-item">
    <img src="path/to/your/image.jpg" alt="Event Photo">
    <div class="gallery-overlay">
        <i class="fas fa-search-plus"></i>
    </div>
</div>
```

### Adding More Employees:

1. Add a new `.team-card` div in the team grid:
```html
<div class="team-card">
    <div class="team-image">
        <img src="path/to/photo.jpg" alt="Employee Name">
    </div>
    <div class="team-info">
        <h3>Employee Name</h3>
        <span class="team-dept">Department</span>
        <p class="team-message">Appreciation message</p>
    </div>
</div>
```

## Customization

### Changing Colors:
Edit the CSS variables in `css/style.css`:
```css
:root {
    --primary: #6B4C9A;
    --secondary: #E91E8C;
    --accent: #D4AF37;
}
```

### Changing Company Name:
- Update in `index.html` at: Hero subtitle, Appreciation section, Footer
- Update in `css/style.css`: Logo text styles

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Credits

- Fonts: Google Fonts (Playfair Display, Poppins)
- Icons: Font Awesome 6
- Placeholder Images: Unsplash

---

Built with ❤️ for RPP Infra Projects Limited
