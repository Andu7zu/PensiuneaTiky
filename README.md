# Pensiunea Tiky Website

A modern, mobile-responsive website for Pensiunea Tiky (Casa Tiky), a holiday apartment and guesthouse in Timișoara, Romania.

## Features

- **Bilingual Website** - Full support for English and Romanian with easy language switching and SVG flag icons
- **Modern Single-Page Design** - Clean, easy navigation with smooth scrolling
- **Fully Responsive** - Optimized for desktop, tablet, and mobile devices
- **SEO Optimized** - Proper meta tags and semantic HTML structure
- **Fast Loading** - Lightweight code with optimized performance
- **Accessible** - ARIA labels and semantic HTML for better accessibility
- **Google Maps Integration** - Embedded map showing exact location
- **Click-to-Call** - Direct phone contact buttons throughout the site
- **Language Preference Memory** - Remembers user's language choice using localStorage

## Structure

```
Pensiunea Tiky/
├── index.html      # Main HTML file with all content sections
├── style.css       # Complete stylesheet with responsive design
├── script.js       # JavaScript for mobile menu and interactions
└── README.md       # This file
```

## Sections Included

1. **Navigation** - Fixed header with smooth scroll links
2. **Hero Section** - Eye-catching introduction with 4.4★ rating badge
3. **About Casa Tiky** - Property description and key highlights
4. **Apartments & Facilities** - Room details and amenities
5. **Gallery** - Photo placeholder grid (ready for real images)
6. **Location** - Address, Google Maps embed, and nearby attractions
7. **Guest Reviews** - Rating display and review highlights
8. **Contact & Booking** - Phone number and booking information
9. **Footer** - Quick links and contact details

## How to Use

### Option 1: Open Directly in Browser
Simply double-click `index.html` to open the website in your default browser.

### Option 2: Use a Local Server (Recommended)
For best results, use a local web server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

**Using Node.js:**
```bash
npx serve
```

**Using VS Code:**
Install the "Live Server" extension and click "Go Live"

## Customization

### Adding Real Photos

1. Create an `images` folder in the project directory
2. Add your photos (recommended sizes: 800x600px for gallery)
3. Replace the gallery placeholders in `index.html`:

```html
<!-- Replace this: -->
<div class="gallery-placeholder">
    <span>🛏️</span>
    <p>Bedroom</p>
</div>

<!-- With this: -->
<img src="images/bedroom.jpg" alt="Bedroom at Pensiunea Tiky">
```

### Updating Colors

Edit the CSS variables in `style.css` (lines 11-19):

```css
:root {
    --primary-color: #2563eb;      /* Main blue color */
    --primary-dark: #1d4ed8;       /* Darker blue for hovers */
    --accent-color: #f59e0b;       /* Star rating color */
    /* ... other colors */
}
```

### Changing Content

All content is in `index.html` with bilingual support. Each text element has two data attributes:

- `data-en` - English text
- `data-ro` - Romanian text

To edit translations, find the element and update the appropriate data attribute:

```html
<!-- Example: -->
<h2 data-en="Welcome to Pensiunea Tiky" data-ro="Bun venit la Pensiunea Tiky">
    Welcome to Pensiunea Tiky
</h2>
```

The initial text content (between the tags) should match the default language (English).

### Language Switching

The language switcher is located in the top right of the navigation bar:

- UK Flag + EN - English
- Romanian Flag + RO - Romanian (Română)

**Flag Icons:** Uses SVG flags that display reliably on all browsers and operating systems, including Windows.

The website automatically:
- Saves the user's language preference in browser localStorage
- Loads the saved preference on next visit
- Updates page title and meta description based on language
- Shows only flag icons on very small screens to save space

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Lightweight: ~40KB total (HTML + CSS + JS)
- No external dependencies except Google Fonts
- Fast loading on slow connections
- Optimized for mobile devices

## Contact Information Displayed

- **Phone:** +40 786 158 562
- **Address:** Strada Dunărea 16, 300402, Timișoara, Romania
- **Rating:** 4.4/5 (127 Google reviews)
- **Google Plus Code:** Q634+85 Timișoara

## Future Enhancements

Consider adding:
- Real property photos
- Testimonials section with actual guest quotes
- Availability calendar
- WhatsApp contact button
- Instagram feed integration
- Cookie consent banner (if required for EU visitors)
- Additional languages (German, Hungarian, etc.)

## Technical Details

- **HTML5** semantic markup
- **CSS3** with CSS Grid and Flexbox
- **Vanilla JavaScript** (no frameworks)
- **Google Fonts** - Inter font family
- **Mobile-first** responsive design

## License

This website is created for Pensiunea Tiky. All content and images are property of the business owner.

---

**Need help?** Contact the developer or open the HTML file in any modern web browser to view the website.
