# Brew Haven - Coffee Shop Website

A modern, production-ready coffee shop website featuring organic luxury design, exceptional performance, and seamless user experience.

## 🎨 Design Philosophy

### Aesthetic Direction: **Organic Luxury**

The design embodies warmth, sophistication, and artisanal quality without pretension. Every element reinforces the coffee experience through:

- **Typography Pairing**: Playfair Display (elegant serif) + Karla (friendly sans-serif)
- **Color Palette**: Deep espresso browns, warm cream, burnt orange accents, soft sage green
- **Visual Language**: Asymmetric layouts, organic shapes, subtle grain textures, generous whitespace

### Key Design Decisions

#### 1. **Color Psychology**
- **Espresso Brown (#2C1810)**: Establishes premium coffee brand identity
- **Burnt Orange (#D4845C)**: Warm, inviting accent that evokes roasted coffee
- **Cream Background (#FAF7F2)**: Soft, paper-like quality that's easy on the eyes
- **Sage Green (#8B9C7E)**: Natural, sustainable undertones

#### 2. **Typography Hierarchy**
- **Display Font (Playfair Display)**: Used for headlines to convey elegance and craft
- **Body Font (Karla)**: Clean, approachable readability for menu items and descriptions
- **Responsive Sizing**: clamp() functions ensure perfect scaling across all devices

#### 3. **Layout Strategy**
- **Asymmetric Grids**: Breaking from rigid symmetry creates visual interest
- **Diagonal Elements**: Hero overlay and section dividers add dynamic movement
- **Negative Space**: Generous padding creates breathing room and luxury feel
- **Z-axis Layering**: Overlapping elements with shadows create depth

#### 4. **Interaction Design**
- **Micro-interactions**: Subtle hover effects on cards and buttons
- **Smooth Transitions**: 0.3s ease timing creates polished feel
- **Scroll Animations**: Fade-in effects reveal content progressively
- **Dark Mode**: Full theme toggle with localStorage persistence

#### 5. **Performance Optimizations**
- **Lazy Loading**: Images load only when entering viewport
- **CSS-only Animations**: Hardware-accelerated transforms
- **Minimal JavaScript**: ~350 lines of vanilla JS, no frameworks
- **Debounced Scroll**: Prevents layout thrashing
- **Modern CSS**: Flexbox + Grid for efficient layouts

## 🚀 Performance Metrics

Expected Lighthouse scores:
- **Performance**: 95-100 (optimized images, minimal JS, efficient CSS)
- **Accessibility**: 95-100 (semantic HTML, ARIA labels, focus states)
- **Best Practices**: 95-100 (HTTPS, modern standards)
- **SEO**: 95-100 (meta tags, semantic structure, mobile-friendly)

## 📁 File Structure

```
brew-haven/
├── index.html          # Main HTML document (semantic, accessible)
├── styles.css          # Complete stylesheet with CSS variables
├── script.js           # Vanilla JavaScript (no dependencies)
└── README.md           # This file
```

## 🎯 Features Implemented

### Core Functionality
✅ Responsive design (mobile-first approach)  
✅ Smooth scroll navigation  
✅ Sticky header with scroll effects  
✅ Mobile hamburger menu  
✅ Dark mode toggle with persistence  
✅ Menu category filtering  
✅ Lazy-loaded gallery images  
✅ Interactive contact form with validation  
✅ Back-to-top button  
✅ Scroll-based animations  
✅ Keyboard navigation support  

### Accessibility Features
✅ Semantic HTML5 elements  
✅ ARIA labels and roles  
✅ Focus-visible states  
✅ Keyboard navigation  
✅ Screen reader friendly  
✅ Reduced motion support  
✅ Color contrast compliance  

### SEO Optimization
✅ Meta descriptions and keywords  
✅ Open Graph tags ready  
✅ Semantic heading hierarchy  
✅ Alt text for images  
✅ Clean URL structure  
✅ Fast loading times  

## 🛠️ Deployment Instructions

### Option 1: Netlify (Recommended)

1. **Initialize Git Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Brew Haven website"
   ```

2. **Deploy to Netlify**
   - Go to [netlify.com](https://www.netlify.com/)
   - Click "Add new site" → "Import an existing project"
   - Connect your Git repository
   - Build settings:
     - Build command: (leave empty)
     - Publish directory: `/`
   - Click "Deploy site"

3. **Custom Domain (Optional)**
   - Go to Site settings → Domain management
   - Add custom domain
   - Update DNS records as instructed

### Option 2: Vercel

1. **Deploy via Vercel CLI**
   ```bash
   npm i -g vercel
   vercel
   ```

2. **Or Deploy via GitHub**
   - Push code to GitHub repository
   - Go to [vercel.com](https://vercel.com/)
   - Import repository
   - Deploy automatically

### Option 3: GitHub Pages

1. **Push to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/brew-haven.git
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Repository Settings → Pages
   - Source: Deploy from main branch
   - Root directory: `/`
   - Save and wait for deployment

### Option 4: Traditional Hosting

1. **Upload via FTP**
   - Connect to your hosting provider
   - Upload all files to `public_html` or `www` directory
   - Ensure proper file permissions (644 for files, 755 for directories)

2. **Web Server Requirements**
   - Any static file server (Apache, Nginx, etc.)
   - HTTPS recommended (Let's Encrypt free SSL)
   - Gzip compression enabled (optional but recommended)

## 🔧 Customization Guide

### Changing Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --color-primary: #D4845C;        /* Main accent color */
    --color-secondary: #8B9C7E;      /* Secondary accent */
    --color-background: #FAF7F2;     /* Background */
    --color-text-primary: #2C1810;   /* Main text */
}
```

### Updating Content

**Menu Items**: Edit the HTML in the Menu Section  
**Gallery Images**: Replace image URLs in Gallery Section  
**Contact Info**: Update Location & Hours section  
**Social Links**: Modify footer social icons  

### Adding Google Analytics

Add before closing `</head>` tag:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-GA-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-GA-ID');
</script>
```

### Integrating Contact Form Backend

Replace the simulation in `script.js` with actual API call:

```javascript
fetch('/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name, email, subject, message })
})
.then(response => response.json())
.then(data => showFormMessage('Message sent!', 'success'))
.catch(error => showFormMessage('Error sending message', 'error'));
```

Backend options:
- **Formspree**: Simple form backend service
- **Netlify Forms**: Built-in form handling
- **EmailJS**: Client-side email sending
- **Custom API**: Node.js, PHP, or serverless function

## 📱 Browser Support

- Chrome/Edge (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- iOS Safari (last 2 versions)
- Android Chrome (last 2 versions)

**Graceful Degradation**: Older browsers receive functional experience with reduced visual effects.

## 🔒 Security Considerations

- No external dependencies (eliminates supply chain risks)
- Client-side form validation only (backend validation required for production)
- CSP headers recommended
- HTTPS strongly recommended
- Regular security audits advised

## 🎓 Technical Highlights

### CSS Architecture
- **CSS Variables**: Consistent theming and easy customization
- **BEM-inspired**: Clear, maintainable class naming
- **Mobile-First**: Min-width media queries
- **No Preprocessor**: Pure CSS3 (easy to maintain)

### JavaScript Patterns
- **Event Delegation**: Efficient event handling
- **Intersection Observer**: Modern lazy loading
- **LocalStorage**: Theme persistence
- **Debouncing**: Performance optimization
- **ES6+**: Modern syntax throughout

### HTML Best Practices
- **Semantic Elements**: `<nav>`, `<section>`, `<article>`, etc.
- **ARIA Labels**: Screen reader support
- **Meta Tags**: SEO and social sharing
- **Valid Markup**: W3C compliant

## 📞 Support & Maintenance

### Regular Updates
- Review and update images quarterly
- Check for broken links monthly
- Update menu items as needed
- Monitor analytics for UX improvements

### Performance Monitoring
- Google PageSpeed Insights
- GTmetrix
- WebPageTest
- Lighthouse CI

## 📄 License

This is a production-ready template. Feel free to customize for your coffee shop or client projects.

## 🙏 Credits

- **Fonts**: Google Fonts (Playfair Display, Karla)
- **Images**: Unsplash (replace with actual photos)
- **Icons**: Hand-coded SVG (no icon library needed)

---

**Built with care for real businesses.**  
Questions? Suggestions? Open an issue or reach out!
