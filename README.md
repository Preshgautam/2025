# Modern Portfolio Website

A beautiful, responsive portfolio website built with HTML, CSS, JavaScript, and Bootstrap with stunning animations and modern design.

## Features

- 🎨 **Modern Design**: Clean and professional design with gradient backgrounds
- 📱 **Fully Responsive**: Works perfectly on all devices and screen sizes
- ✨ **Smooth Animations**: AOS (Animate On Scroll) library for engaging animations
- 🎯 **Interactive Elements**: Hover effects, smooth scrolling, and dynamic content
- 🚀 **Fast Loading**: Optimized for performance with minimal dependencies
- 🎭 **Dark/Light Theme**: Toggle between light and dark themes
- 📊 **Skill Bars**: Animated progress bars for skills section
- 🖼️ **Portfolio Gallery**: Interactive portfolio with hover effects
- 📧 **Contact Form**: Functional contact form with validation
- 🔧 **Customizable**: Easy to customize colors, content, and styling

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive functionality and animations
- **Bootstrap 5**: Responsive framework and components
- **Font Awesome**: Icons for better visual appeal
- **Google Fonts**: Poppins font family
- **AOS Library**: Animate On Scroll animations

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Getting Started

### 1. Download/Clone the Project

```bash
# Clone the repository (if using git)
git clone <repository-url>

# Or download the files directly
```

### 2. Customize the Content

#### Personal Information
Edit the `index.html` file to update your personal information:

```html
<!-- Update your name -->
<h1 class="display-4 fw-bold text-white mb-4">
    Hi, I'm <span class="text-primary">Your Name</span>
</h1>

<!-- Update your title -->
<h2 class="h3 text-light mb-4">Full Stack Developer</h2>

<!-- Update your description -->
<p class="lead text-light mb-4">
    I create beautiful, functional, and user-friendly websites and applications.
    Passionate about turning ideas into reality through code.
</p>
```

#### Skills Section
Update your skills in the about section:

```html
<div class="skill-item mb-3">
    <div class="d-flex justify-content-between">
        <span>Your Skill</span>
        <span>90%</span>
    </div>
    <div class="progress">
        <div class="progress-bar" style="width: 90%"></div>
    </div>
</div>
```

#### Services
Customize the services section with your offerings:

```html
<div class="service-card">
    <div class="service-icon">
        <i class="fas fa-code"></i>
    </div>
    <h4>Your Service</h4>
    <p>Description of your service.</p>
</div>
```

#### Portfolio Projects
Add your projects to the portfolio section:

```html
<div class="portfolio-item">
    <div class="portfolio-image">
        <img src="path-to-your-image.jpg" alt="Project Name" class="img-fluid">
        <div class="portfolio-overlay">
            <div class="portfolio-content">
                <h5>Project Name</h5>
                <p>Project description</p>
                <a href="project-link" class="btn btn-light btn-sm">View Project</a>
            </div>
        </div>
    </div>
</div>
```

### 3. Customize Colors and Styling

Edit the `styles.css` file to change colors and styling:

```css
/* Primary color */
:root {
    --primary-color:rgb(0, 255, 136);
    --secondary-color: #0056b3;
}

/* Update gradient colors */
.hero-section {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### 4. Add Your Images

Replace placeholder images with your own:
- Profile picture in the about section
- Portfolio project images
- Any other images you want to include

### 5. Update Social Links

Edit the footer section to include your social media links:

```html
<div class="social-links">
    <a href="your-github" class="social-link"><i class="fab fa-github"></i></a>
    <a href="your-linkedin" class="social-link"><i class="fab fa-linkedin"></i></a>
    <a href="your-twitter" class="social-link"><i class="fab fa-twitter"></i></a>
    <a href="your-instagram" class="social-link"><i class="fab fa-instagram"></i></a>
</div>
```

## Features Explained

### Animations
- **AOS Animations**: Elements animate as they come into view
- **Floating Cards**: Service cards have a subtle floating animation
- **Hover Effects**: Interactive elements respond to user interaction
- **Skill Bars**: Animated progress bars for skills
- **Typing Effect**: Hero text types out on page load

### Responsive Design
- Mobile-first approach
- Bootstrap grid system
- Flexible layouts that adapt to all screen sizes
- Touch-friendly navigation

### Performance Optimizations
- Minimal external dependencies
- Optimized CSS and JavaScript
- Fast loading times
- Smooth scrolling

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to repository Settings > Pages
3. Select source branch (usually `main`)
4. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to Netlify
2. Your site will be deployed automatically
3. Get a custom domain if needed

### Vercel
1. Connect your GitHub repository to Vercel
2. Deploy automatically on every push
3. Get a custom domain and SSL certificate

## Customization Tips

### Adding New Sections
1. Create a new section in `index.html`
2. Add corresponding styles in `styles.css`
3. Include animations with AOS attributes

### Changing Animations
Modify the AOS attributes in HTML:
```html
<div data-aos="fade-up" data-aos-delay="200">
    <!-- Your content -->
</div>
```

### Adding More Interactive Features
Edit `script.js` to add new functionality:
```javascript
// Example: Add a new animation
function newAnimation() {
    // Your animation code
}
```

## Troubleshooting

### Common Issues

1. **Animations not working**: Make sure AOS library is loaded
2. **Images not loading**: Check file paths and image URLs
3. **Responsive issues**: Test on different devices and screen sizes
4. **Performance issues**: Optimize images and minimize external requests

### Performance Tips

- Compress images before uploading
- Minimize external requests
- Use CDN for external libraries
- Optimize CSS and JavaScript

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help customizing your portfolio:
1. Check the code comments for guidance
2. Refer to Bootstrap documentation for components
3. Visit AOS library documentation for animations
4. Test thoroughly on different devices

## Credits

- **Bootstrap**: Frontend framework
- **Font Awesome**: Icons
- **Google Fonts**: Typography
- **AOS**: Scroll animations
- **Unsplash**: Placeholder images

---

**Happy coding! 🚀**

Feel free to customize this portfolio to make it uniquely yours. The code is well-commented and structured for easy modification. 