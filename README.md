# FokusBar Website

Premium wellness vending website for modern workplaces.

![FokusBar Logo](images/logo_final.png)

## 📋 Overview

FokusBar is a premium grab-and-go wellness vending solution featuring nootropic drinks, adaptogenic blends, probiotic kombucha, natural energy boosters, and clean protein bars for workplaces.

## 🚀 Features

- **Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, elegant design with smooth animations
- **Lead Generation Form** - Contact form integrated with Formspree
- **SEO Optimized** - Comprehensive SEO implementation

## 📁 Project Structure

```
fokusbar_site/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Stylesheet
├── images/
│   ├── logo_final.png  # Logo
│   ├── vending.png     # Hero vending machine image
│   └── uniform_*.png   # Product category images
├── sitemap.xml         # XML sitemap for SEO
├── robots.txt          # Robots file for crawlers
└── README.md           # This file
```

## 🔧 Setup

1. Clone or download the project
2. Open `index.html` in a browser, or
3. Deploy to any static hosting service (Netlify, Vercel, GitHub Pages, etc.)

### Form Setup

The contact form uses [Formspree](https://formspree.io). To activate:

1. Create a free account at formspree.io
2. Create a new form and get your form ID
3. Replace `your-form-id` in the form action URL:
   ```html
   <form action="https://formspree.io/f/YOUR-FORM-ID" method="POST">
   ```

## 🎨 Customization

### Colors

Edit CSS custom properties in `css/style.css`:

```css
:root {
    --color-cream: #faf7f2;
    --color-terracotta: #c9a575;
    --color-olive: #7a8b6e;
    --color-charcoal: #2d2d2d;
    /* ... */
}
```

### Domain

Update the domain in these files after deployment:

- `index.html` - canonical URL, Open Graph tags, structured data
- `sitemap.xml` - all URL entries
- `robots.txt` - sitemap location

## 📈 SEO Features

### Meta Tags
- Title, description, keywords
- Open Graph (Facebook/LinkedIn)
- Twitter Cards
- Canonical URL
- Robots directives

### Structured Data (JSON-LD)
- Organization schema
- LocalBusiness schema
- Product schema
- FAQPage schema
- Service schema

### Technical SEO
- Sitemap.xml
- Robots.txt
- Semantic HTML5 elements
- Accessibility features (ARIA labels, skip links)
- Image optimization (lazy loading, dimensions)
- Preconnect hints for external resources

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📱 Sections

1. **Header** - Logo navigation
2. **Hero** - Main value proposition with CTA
3. **About** - What is FokusBar
4. **Products** - Product categories (Nootropics, Adaptogens, Coffee, Kombucha)
5. **Benefits** - Why choose FokusBar
6. **How It Works** - 3-step process
7. **Venues** - Target venues/industries
8. **Contact** - Lead generation form
9. **Footer** - Navigation and copyright

## 📄 License

© 2026 FokusBar. All rights reserved.

## 📞 Contact

For inquiries about FokusBar wellness vending machines, fill out the contact form on the website.
