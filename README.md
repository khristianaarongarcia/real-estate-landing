# Prestige Properties - Real Estate Landing Page

A modern, elegant real estate landing page designed to showcase luxury properties and professional real estate services. This project features a sophisticated design with property listings, agent profiles, and lead generation functionality.

![Prestige Properties Preview](https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=1200&h=630&fit=crop)

## ✨ Features

- **Modern Hero Section** - Full-screen hero with property search functionality
- **Advanced Property Search** - Filter by location, type, and price range
- **Featured Properties** - Interactive property cards with filtering
- **Agent Profiles** - Professional team member showcase
- **Client Testimonials** - Trust-building social proof section
- **Contact Form** - Lead capture with interest selection
- **Responsive Design** - Optimized for all devices
- **Smooth Animations** - Scroll-triggered animations and transitions

## 🛠️ Technologies

- **HTML5** - Semantic markup structure
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **JavaScript** - Vanilla JS for interactivity
- **Google Fonts** - Poppins & Playfair Display typography
- **Font Awesome 6** - Modern icon library
- **Unsplash** - High-quality property images

## 📁 Project Structure

```
real-estate-landing/
├── index.html      # Main HTML document
├── styles.css      # Complete stylesheet
├── script.js       # JavaScript functionality
└── README.md       # Project documentation
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/real-estate-landing.git
   ```

2. **Navigate to project directory**
   ```bash
   cd real-estate-landing
   ```

3. **Open in browser**
   - Simply open `index.html` in your preferred browser
   - Or use a local server like Live Server for VS Code

## 🎨 Design Features

### Color Scheme
- **Primary Color**: `#1a5f7a` (Deep Teal)
- **Secondary Color**: `#c9a227` (Gold)
- **Dark Color**: `#1a1a2e` (Navy)
- **Light Background**: `#f8f9fa`

### Typography
- **Headings**: Playfair Display (serif, elegant)
- **Body Text**: Poppins (sans-serif, modern)

### Key Sections
1. **Navigation** - Sticky navbar with scroll effects
2. **Hero** - Property search with statistics
3. **Features** - Service highlights
4. **Properties** - Filterable property listings
5. **About** - Company information
6. **Agents** - Team member profiles
7. **Testimonials** - Client reviews
8. **CTA** - Call-to-action section
9. **Contact** - Contact form and information
10. **Footer** - Links and newsletter signup

## ⚡ JavaScript Functionality

- **Sticky Navbar** - Background change on scroll
- **Mobile Menu** - Animated hamburger toggle
- **Property Filtering** - Category-based filtering
- **Favorite Toggle** - Heart icon interaction
- **Smooth Scrolling** - Navigation and CTA links
- **Scroll Animations** - Intersection Observer API
- **Counter Animation** - Animated statistics
- **Form Handling** - Validation and feedback

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet Landscape**: 992px - 1199px
- **Tablet Portrait**: 768px - 991px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 Customization

### Adding Properties
Properties are added as cards in the `properties-grid`:

```html
<div class="property-card" data-type="house">
    <div class="property-image">
        <img src="your-image-url" alt="Property Name">
        <span class="property-badge featured">Featured</span>
        <span class="property-type">House</span>
    </div>
    <div class="property-content">
        <div class="property-price">$X,XXX,XXX</div>
        <h3>Property Name</h3>
        <p class="property-location">Location</p>
        <div class="property-features">
            <span>X Beds</span>
            <span>X Baths</span>
            <span>X,XXX sqft</span>
        </div>
    </div>
</div>
```

### Adding Agents
Agent profiles follow this structure:

```html
<div class="agent-card">
    <div class="agent-image">
        <img src="agent-photo-url" alt="Agent Name">
    </div>
    <div class="agent-info">
        <h3>Agent Name</h3>
        <span class="agent-title">Title/Specialty</span>
        <div class="agent-stats">...</div>
    </div>
</div>
```

### Changing Colors
Update CSS custom properties in `:root`:

```css
:root {
    --primary: #your-color;
    --secondary: #your-accent;
    --dark: #your-dark;
}
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 👤 Author

**Your Name**
- Portfolio: [yourwebsite.com](https://yourwebsite.com)
- GitHub: [@yourusername](https://github.com/yourusername)

## 🙏 Acknowledgments

- Property images from [Unsplash](https://unsplash.com)
- Avatar images from [Pravatar](https://pravatar.cc)
- Icons from [Font Awesome](https://fontawesome.com)
- Fonts from [Google Fonts](https://fonts.google.com)

---

⭐ If you found this project helpful, please give it a star!
