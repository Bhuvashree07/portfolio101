# Developer Portfolio Website

A modern, responsive developer portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Clean Hero Section** - Eye-catching introduction with name, title, and tagline
- **About Me Section** - Profile picture and bio with contact information
- **Projects Showcase** - 3 featured projects with images, descriptions, and tech tags
- **Skills Section** - Progress bars and icons displaying technical proficiencies
- **Contact Form** - Functional form with name, email, and message fields
- **Social Media Links** - Quick access to GitHub, LinkedIn, Twitter, and CodePen
- **Smooth Scrolling** - Seamless navigation between sections
- **Responsive Design** - Optimized for mobile, tablet, and desktop
- **Modern Animations** - Subtle effects for enhanced user experience

## Technologies Used

- HTML5
- CSS3 (with CSS Variables and Flexbox/Grid)
- Vanilla JavaScript (ES6+)
- Google Fonts (Poppins)
- Font Awesome Icons

## Customization Guide

### 1. Personal Information
Edit `index.html` to update:
- Name in the hero section (line 32)
- Job title (line 33)
- Tagline (line 34)
- About Me bio (lines 48-50)
- Location and email (lines 52-59)

### 2. Projects
Replace placeholder projects in `index.html` (lines 68-130):
- Update project images (use your own or services like Unsplash)
- Modify project titles and descriptions
- Change technology tags
- Add project links

### 3. Skills
Adjust skill percentages in `index.html` (lines 140-190):
- Modify the `style="width: X%"` attribute for each skill bar
- Add or remove skills as needed
- Update tool icons in the icons grid

### 4. Color Scheme
Customize colors in `styles.css` (lines 9-15):
```css
--primary-color: #6366f1;    /* Main brand color */
--secondary-color: #8b5cf6;  /* Secondary accent */
--accent-color: #ec4899;     /* Highlight color */
```

### 5. Images
Replace placeholder images:
- Profile picture: Line 46 in `index.html`
- Project images: Lines 72, 92, 112 in `index.html`
- Use your own images or free stock photos

### 6. Social Media Links
Update social links in `index.html` (lines 212-217):
- Replace `#` with your actual profile URLs

### 7. Contact Form
The form currently shows an alert. To make it functional:
- Integrate with a backend service (e.g., FormSpree, EmailJS)
- Or use a serverless function (e.g., Netlify Functions, Vercel)

## Installation

1. Download or clone the repository
2. Open `index.html` in your browser
3. No build process or dependencies required!

## Deployment

Deploy to any static hosting service:
- **GitHub Pages**: Push to a repo and enable Pages
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your Git repository
- **Surge**: Run `surge` in the project directory

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Free to use for personal and commercial projects.

## Credits

- Icons: Font Awesome
- Fonts: Google Fonts (Poppins)
