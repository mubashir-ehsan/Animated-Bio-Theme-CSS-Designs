# Shmo Card Link in Bio Themes

A collection of 3 distinct mobile-first "Link in Bio" themes designed for the Shmo Card digital business-card platform. Each theme features unique visual styles, smooth animations, and interactive button effects optimized for mobile devices.

## 🎨 Themes Overview

### 1. Minimalist Modern (`theme1-minimal`)
- **Style**: Clean, contemporary design with subtle animations
- **Color Palette**: Blue gradients with soft grays
- **Best For**: Professionals seeking a clean, approachable aesthetic
- **Key Features**: 
  - Subtle hover effects and smooth transitions
  - Dot loading animation
  - Success feedback animations
  - Grid-based social links

### 2. Futuristic Cyber (`theme2-futuristic`)
- **Style**: Cyberpunk aesthetic with neon glowing effects
- **Color Palette**: Cyan, magenta, and purple neon accents
- **Best For**: Tech creators, gamers, and digital artists
- **Key Features**:
  - Holographic button effects
  - Animated grid background
  - Glowing social icons
  - Terminal-style contact prompt
  - Cyber glitch animations

### 3. Classy Elegant (`theme3-classy`)
- **Style**: Sophisticated luxury design with refined typography
- **Color Palette**: Purple gradients with gold accents
- **Best For**: Luxury brands, consultants, and premium services
- **Key Features**:
  - Elegant typography (Playfair Display + Inter)
  - Underline hover animations
  - Diamond decoration elements
  - Refined loading animations
  - Premium card styling

## 🚀 Quick Start

1. **Choose a theme** from the three available options
2. **Copy the HTML and CSS files** to your project
3. **Customize the content**:
   - Replace placeholder images with your profile photo
   - Update name, title, and bio text
   - Modify social media links
   - Adjust colors in the CSS if needed

## 🛠️ Customization Guide

### HTML Structure
Each theme follows the same basic structure:

```html
<div class="container">
  <div class="profile-section">
    <!-- Profile image, name, title, bio -->
  </div>
  
  <div class="links-section">
    <!-- Primary CTA button -->
    <!-- Social links grid -->
    <!-- Secondary actions -->
    <!-- Contact prompt -->
  </div>
  
  <div class="footer">
    <!-- Footer content -->
  </div>
</div>
```

### Button Classes
All themes include these button variations:

- `.btn-primary` - Main call-to-action button with loading animation
- `.btn-secondary` - Secondary action button
- `.btn-outline` - Outlined button style
- `.btn-ghost` - Subtle ghost button

### Social Link Classes
- `.social-btn` - Base social button style
- Platform-specific hover effects (Instagram, LinkedIn, etc.)

### Animation Classes
- `.btn-loader` - Loading animation container
- `.btn-success` - Success feedback animation
- Various hover and active states

## ⚙️ Technical Details

### Dependencies
- **Font Awesome 6.4.0** - For social media icons
- **Google Fonts** (Theme 3 only) - Playfair Display and Inter
- **Vanilla CSS** - All animations use pure CSS (keyframes, transitions)
- **Lightweight JavaScript** - For button loading states (optional)

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile-first responsive design
- Touch-friendly interactions
- CSS Grid and Flexbox support required

### Performance
- Optimized for mobile devices
- Minimal JavaScript (inline scripts only)
- Efficient CSS animations using `transform` and `opacity`
- No external heavy frameworks

## 📱 Mobile Optimization

All themes are designed with mobile-first principles:

- **Touch-friendly sizing**: Buttons and links are minimum 44px for easy tapping
- **Responsive breakpoints**: Optimized for screens 480px and below
- **Hover state handling**: Disabled on touch devices, active states enhanced
- **Fast loading**: Lightweight assets and efficient code

## 🎯 Implementation Tips

### For Shmo Card Integration:
1. Copy the complete HTML structure
2. Replace the CSS link with your hosted version
3. Update all placeholder content
4. Test on multiple devices
5. Optimize images for web (120x120px recommended)

### Customization Options:
- **Colors**: Modify CSS variables or color values
- **Fonts**: Replace Google Fonts with your brand fonts
- **Images**: Use your actual profile photo and brand assets
- **Content**: Adjust text to match your brand voice
- **Timing**: Modify animation durations in CSS

### Animation Timing Reference:
- **Hover transitions**: 0.3s cubic-bezier
- **Loading animations**: 1.4s - 2s duration
- **Success feedback**: 0.5s - 0.7s
- **Background animations**: 2s - 20s infinite loops

## 📁 File Structure

```
shmo-card-themes/
├── theme1-minimal.html
├── theme1-minimal.css
├── theme2-futuristic.html
├── theme2-futuristic.css
├── theme3-classy.html
├── theme3-classy.css
└── README.md
```

## 🧪 Testing Checklist

Before deployment, verify:
- [ ] All buttons are responsive on mobile
- [ ] Loading animations work correctly
- [ ] Social links open in new tabs
- [ ] Images load properly and are optimized
- [ ] Text is readable on all screen sizes
- [ ] Animations perform smoothly
- [ ] No console errors in browser dev tools

## 🔄 Updates & Maintenance

These themes are designed to be self-contained and require minimal maintenance. Updates typically involve:
- Content changes (text, images, links)
- Color scheme adjustments
- Adding/removing social platforms
- Performance optimizations

## 📄 License

These themes are provided for use with Shmo Card platform. Feel free to customize and modify for your specific needs.

---

*Created for Shmo Card digital business-card platform*
*Mobile-first design • Smooth animations • Professional aesthetics*