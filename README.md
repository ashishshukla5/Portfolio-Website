# Ashish Shukla - Portfolio Website

A modern, responsive portfolio website showcasing skills, projects, and professional information. Built with HTML5, CSS3, and JavaScript, featuring a clean design with smooth animations and mobile-first approach.

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern UI/UX**: Clean and professional design with smooth animations
- **Interactive Navigation**: Smooth scrolling navigation with active link highlighting
- **Mobile-First**: Optimized for mobile devices with hamburger menu
- **Contact Form**: Functional contact form with validation
- **Project Showcase**: Dedicated section to display projects with technologies used
- **Skills Display**: Visual representation of technical and soft skills
- **Education Timeline**: Timeline-based education and certification display
- **Social Links**: Integration with professional social media profiles
- **Smooth Animations**: CSS animations and JavaScript interactions
- **SEO Optimized**: Proper meta tags and semantic HTML structure

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality and animations
- **Font Awesome**: Icons for skills and social links
- **Google Fonts**: Poppins font family for typography

### Features & Libraries
- **Responsive Grid System**: CSS Grid and Flexbox for layouts
- **CSS Animations**: Keyframe animations and transitions
- **Intersection Observer API**: Scroll-based animations
- **Form Validation**: Client-side email and form validation
- **Smooth Scrolling**: Native smooth scrolling behavior

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
├── Formal Pic.png      # Profile picture
├── README.md           # Project documentation
└── DEPLOYMENT.md       # Deployment instructions
```

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Basic knowledge of HTML, CSS, and JavaScript (for customization)

### Installation

1. **Clone or Download**
   ```bash
   # If using Git
   git clone <repository-url>
   cd portfolio-website
   
   # Or download and extract the ZIP file
   ```

2. **Open the Website**
   ```bash
   # Simply open index.html in your browser
   # Or use a local server for better development experience
   ```

3. **Using Local Server (Recommended)**
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```

4. **Access the Website**
   - Open your browser and navigate to `http://localhost:8000`

## 🎨 Customization

### Personal Information
Update the following sections in `index.html`:

1. **Hero Section** (Lines 47-58):
   ```html
   <h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
   <p class="hero-subtitle">Your professional title</p>
   <p class="hero-description">Your brief description</p>
   ```

2. **About Section** (Lines 75-95):
   - Update personal description
   - Modify statistics (projects, technologies, dedication)

3. **Skills Section** (Lines 105-180):
   - Add/remove programming languages
   - Update frameworks and tools
   - Modify soft skills

4. **Projects Section** (Lines 190-280):
   - Replace project cards with your own projects
   - Update project descriptions and technologies
   - Add actual GitHub and live demo links

5. **Education Section** (Lines 290-340):
   - Update educational background
   - Modify institutions and dates
   - Add certifications

6. **Contact Section** (Lines 350-420):
   - Update contact information
   - Modify social media links
   - Customize location

### Profile Picture
1. Replace `Formal Pic.png` with your own profile picture
2. Ensure the image is square and high quality (recommended: 300x300px)
3. Update the image path in the HTML if needed

### Styling Customization
Modify `styles.css` to customize:

1. **Color Scheme**:
   ```css
   :root {
       --primary-color: #007bff;
       --secondary-color: #667eea;
       --accent-color: #ffd700;
   }
   ```

2. **Fonts**: Update Google Fonts import in HTML head
3. **Animations**: Modify keyframe animations and transition durations
4. **Layout**: Adjust grid layouts and spacing

## 📱 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Development

### File Structure Overview

- **`index.html`**: Main structure with semantic HTML5 elements
- **`styles.css`**: Comprehensive styling with responsive design
- **`script.js`**: Interactive functionality and animations

### Key Features Implementation

1. **Responsive Navigation**:
   - Mobile hamburger menu
   - Smooth scrolling to sections
   - Active link highlighting

2. **Animations**:
   - Intersection Observer for scroll-triggered animations
   - CSS keyframe animations
   - Hover effects and transitions

3. **Contact Form**:
   - Client-side validation
   - Notification system
   - Form reset functionality

4. **Performance Optimizations**:
   - Optimized images
   - Minified CSS/JS (for production)
   - Efficient animations

## 🚀 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions to various platforms including:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Traditional web hosting

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Contact

- **Email**: ashishshukla9237@gmail.com
- **LinkedIn**: [Ashish Shukla](https://www.linkedin.com/in/ashishhshuklaa/)
- **GitHub**: [ashishshukla5](https://github.com/ashishshukla5)

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Unsplash for stock images (if used)
- CSS Grid and Flexbox for modern layouts

---

**Note**: This portfolio template is designed to be easily customizable and deployable. Feel free to modify it according to your needs and preferences.