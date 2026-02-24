# PRODIGY_WD_04 - Personal Portfolio Website

![Project Status](https://img.shields.io/badge/Status-Complete-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/DheerajSai24/PRODIGY_WD_04)

## 🔗 Repository Link

**GitHub:** [https://github.com/DheerajSai24/PRODIGY_WD_04](https://github.com/DheerajSai24/PRODIGY_WD_04)

## 📋 Project Overview

A modern, fully responsive personal portfolio website built for the **Prodigy InfoTech Web Development Internship**. This portfolio showcases professional skills, projects, and provides multiple ways for visitors to get in touch.

## ✨ Features

### 🎨 Design Features
- **Modern Dark Theme** with purple gradient accents
- **Fully Responsive** - Works seamlessly on all devices
- **Smooth Animations** - Fade-in, slide-in, and float effects
- **Interactive UI Elements** - Hover effects and transitions
- **Professional Layout** - Clean and organized sections

### 🚀 Functional Features
- **Fixed Navigation Bar** - Stays visible while scrolling
- **Smooth Scrolling** - Navigate between sections effortlessly
- **Active Link Highlighting** - Shows current section in navbar
- **Animated Skill Bars** - Progress bars animate when scrolled into view
- **Circular Skill Progress** - Professional skills displayed in circular charts
- **Project Cards** - Interactive hover effects with overlay links
- **Contact Form** - Fully functional form with validation
- **Scroll to Top Button** - Quick navigation back to top
- **Mobile Menu** - Hamburger menu for mobile devices
- **Typing Effect** - Animated job title in hero section
- **Floating Icons** - Animated technology icons
- **Social Media Links** - Connect on various platforms

## 📂 Project Structure

```
PRODIGY_WD_04/
├── index.html          # Main HTML file
├── style.css           # Stylesheet with responsive design
├── script.js           # JavaScript for interactivity
├── assets/             # Folder for images and resources
└── README.md           # Project documentation
```

## 🎯 Sections Explained

### 1. **Home / Hero Section**
- Welcoming message with name and title
- Animated typing effect for job roles
- Call-to-action buttons (View Work, Get In Touch)
- Social media links
- Floating technology icons (HTML, CSS, JS, React)
- Scroll indicator

### 2. **About Me**
- Professional introduction
- Personal background and journey
- Key information cards (Experience, Education, Location)
- Download CV button

### 3. **Skills**
- **Technical Skills** - Linear progress bars for:
  - HTML5 (90%)
  - CSS3/SASS (85%)
  - JavaScript (80%)
  - React.js (75%)
  - Node.js (70%)
- **Professional Skills** - Circular progress indicators for:
  - Creativity (90%)
  - Communication (85%)
  - Problem Solving (95%)
  - Teamwork (88%)

### 4. **Projects**
- Grid layout of 6 project cards
- Each card includes:
  - Project image/icon
  - Project title and description
  - Technology tags
  - Hover overlay with demo and GitHub links
- Sample projects included:
  - E-Commerce Website
  - Weather App
  - Task Management System
  - Personal Blog
  - Recipe Finder
  - Analytics Dashboard

### 5. **Contact**
- Contact information display:
  - Email address
  - Phone number
  - Location
- Social media links
- Working contact form with:
  - Name field
  - Email field
  - Subject field
  - Message textarea
  - Submit button with success notification

### 6. **Footer**
- Portfolio branding
- Quick navigation links
- Social media icons
- Copyright information
- Attribution note

## 🛠️ Technologies Used

- **HTML5**
  - Semantic markup
  - Accessibility attributes
  - Meta tags for SEO
  - Font Awesome icons

- **CSS3**
  - CSS Variables for theming
  - Flexbox and Grid layouts
  - CSS Animations
  - Media queries for responsiveness
  - Gradient backgrounds
  - Custom scrollbar styling

- **JavaScript (ES6+)**
  - Intersection Observer API
  - Smooth scrolling
  - Event listeners
  - DOM manipulation
  - Typing animation effect
  - Form handling
  - Scroll detection
  - Mobile menu toggle

## 🎨 Color Scheme

```css
Primary Color:    #6366f1 (Indigo)
Secondary Color:  #8b5cf6 (Purple)
Accent Color:     #ec4899 (Pink)
Dark Background:  #0f172a (Navy)
Card Background:  #1e293b (Slate)
Text Primary:     #f1f5f9 (Light)
Text Secondary:   #94a3b8 (Gray)
```

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px to 1023px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🚀 How to Use

1. **Clone or Download** the project files
2. **Extract** to your desired location
3. **Open** `index.html` in your web browser
4. **Customize** the content:
   - Replace "Your Name" with your actual name
   - Update contact information
   - Add your social media links
   - Customize project descriptions
   - Add actual project links
   - Update skills and percentages
   - Add your photo/profile image

## 💡 Customization Guide

### Change Personal Information
```html
<!-- In index.html, Hero Section -->
<h1 class="hero-title">
    <span class="name">Your Name</span>
</h1>
```

### Update Skills
```html
<!-- In index.html, Skills Section -->
<div class="skill-bar">
    <div class="skill-info">
        <span class="skill-name">HTML5</span>
        <span class="skill-percentage">90%</span>
    </div>
    <div class="progress-bar">
        <div class="progress" data-progress="90"></div>
    </div>
</div>
```

### Add Projects
```html
<!-- In index.html, Projects Section -->
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">
            <i class="fas fa-laptop-code"></i>
        </div>
        <div class="project-overlay">
            <div class="project-links">
                <a href="#" class="project-link">
                    <i class="fas fa-external-link-alt"></i>
                </a>
                <a href="#" class="project-link">
                    <i class="fab fa-github"></i>
                </a>
            </div>
        </div>
    </div>
    <div class="project-info">
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">
            Your project description here.
        </p>
        <div class="project-tech">
            <span class="tech-tag">Tech1</span>
            <span class="tech-tag">Tech2</span>
        </div>
    </div>
</div>
```

### Change Colors
```css
/* In style.css, change CSS variables */
:root {
    --primary-color: #your-color;
    --secondary-color: #your-color;
}
```

## 🎯 Key JavaScript Functions

- `updateActiveNavLink()` - Highlights active navigation link
- `typeEffect()` - Creates typing animation effect
- `showNotification()` - Displays success/error messages
- `Intersection Observer` - Triggers animations on scroll
- `Smooth Scrolling` - Navigates between sections
- `Mobile Menu Toggle` - Opens/closes hamburger menu

## 📋 Browser Support

- ✅ Chrome (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Edge (Latest)
- ✅ Opera (Latest)

## 🔧 Future Enhancements

- [ ] Add actual images to replace placeholders
- [ ] Integrate backend for contact form
- [ ] Add blog section
- [ ] Implement dark/light mode toggle
- [ ] Add testimonials section
- [ ] Include resume download functionality
- [ ] Add Google Analytics
- [ ] Implement lazy loading for images
- [ ] Add loading animations
- [ ] Include more project details

## 📝 License

This project is created for educational purposes as part of the **Prodigy InfoTech Web Development Internship**. Feel free to use and modify for your own portfolio.

## 👤 Author

**Dheeraj Sai**
- GitHub: [@DheerajSai24](https://github.com/DheerajSai24)
- Repository: [PRODIGY_WD_04](https://github.com/DheerajSai24/PRODIGY_WD_04)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- **Prodigy InfoTech** for the internship opportunity
- **Font Awesome** for the icon library
- Design inspiration from modern portfolio trends

---

**Built with ❤️ for Prodigy InfoTech Internship**

*Last Updated: February 2026*
