# Professional CV & Portfolio Website

A comprehensive, modern, and professional personal CV/portfolio website built with HTML5, CSS3, and vanilla JavaScript. Fully responsive, accessible, and optimized for GitHub Pages deployment.

## 🚀 Features

- **Fully Responsive**: Mobile-first design that works perfectly on all devices
- **Modern Design**: Clean, professional aesthetic with smooth animations
- **Dark Mode**: Optional dark mode toggle for better viewing experience
- **Fast Loading**: Optimized for performance with minimal dependencies
- **Accessible**: WCAG 2.1 AA compliant with proper ARIA labels and semantic HTML
- **SEO Optimized**: Comprehensive meta tags, Open Graph, and structured data (JSON-LD)
- **Cross-Browser Compatible**: Works on all modern browsers
- **Print Friendly**: Optimized print stylesheet for PDF generation

## 📁 File Structure

```
MyCV/
├── index.html              # Main HTML file (required for GitHub Pages)
├── styles.css              # All styles and responsive design
├── assets/
│   ├── images/
│   │   ├── profile-placeholder.jpg
│   │   └── project-placeholder.jpg
│   └── icons/
└── README.md               # This file
```

## 🛠️ Deployment to GitHub Pages

### Step-by-Step Instructions:

1. **Create a GitHub Repository**
   - Go to GitHub and create a new repository
   - Name it **"MyCV"** (or any name you prefer)
   - Set it to **Public** (required for free GitHub Pages)
   - Initialize with a README (optional)

2. **Upload Your Files**
   - Clone the repository to your local machine:
     ```bash
     git clone https://github.com/[your-username]/MyCV.git
     cd MyCV
     ```
   - Copy all project files maintaining the folder structure
   - Ensure `index.html` is in the root directory
   - Commit and push your files:
     ```bash
     git add .
     git commit -m "Initial commit: Professional CV website"
     git push origin main
     ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click on **Settings** → **Pages**
   - Under **Source**, select:
     - Branch: `main` (or `master`)
     - Folder: `/ (root)`
   - Click **Save**

4. **Access Your Website**
   - Wait 2-5 minutes for deployment
   - Your site will be available at:
     `https://[your-username].github.io/MyCV`
   - Example: `https://johndoe.github.io/MyCV`

## 🎨 Customization Guide

### 1. Personal Information

#### Contact Information (Multiple Locations)
Search for `[YOUR FULL NAME]`, `[YOUR EMAIL ADDRESS]`, etc. and replace with your information:

- **Name**: Replace all instances of `[YOUR FULL NAME]`
- **Email**: Replace `[YOUR EMAIL ADDRESS]` (appears in contact section, footer, and meta tags)
- **Phone**: Replace `[YOUR PHONE NUMBER]`
- **Location**: Replace `[YOUR CITY, COUNTRY]`
- **LinkedIn**: Replace `[YOUR LINKEDIN URL]`
- **GitHub**: Replace `[YOUR GITHUB URL]`
- **Twitter**: Replace `[YOUR TWITTER URL]` (optional, can be removed if not used)

**Quick Find Locations:**
- Line ~15: Meta description
- Line ~20: Open Graph tags
- Line ~30: JSON-LD structured data
- Line ~50: Hero section
- Line ~120: Contact information section
- Line ~400: Contact form section
- Line ~450: Footer

#### Professional Headline
- Line ~55: Replace `[YOUR PROFESSIONAL HEADLINE]` (e.g., "Senior Software Engineer", "UX Designer")
- Line ~56: Replace `[YOUR BRIEF TAGLINE OR VALUE PROPOSITION]` (e.g., "Building digital experiences that matter")

#### Navigation Brand
- Line ~40: Replace `[YOUR INITIALS]` with your initials or name

### 2. About Me Section

Replace the three placeholder paragraphs (lines ~75-85):
```html
<p class="lead">
    [WRITE YOUR PERSONAL INTRODUCTION HERE - PARAGRAPH 1]
    <!-- First paragraph: Who you are, background, current role -->
</p>
<p>
    [WRITE YOUR PERSONAL INTRODUCTION HERE - PARAGRAPH 2]
    <!-- Second paragraph: Experience and expertise -->
</p>
<p>
    [WRITE YOUR PERSONAL INTRODUCTION HERE - PARAGRAPH 3]
    <!-- Third paragraph: Passions, motivations, goals, aspirations -->
</p>
```

### 3. Skills Section

#### Technical Skills (Progress Bars)
Replace placeholder skills (lines ~130-160):
```html
<span class="skill-name">[Skill 1]</span>
<span class="skill-level">90%</span>
```
Update both the skill name and percentage level.

#### Soft Skills & Tools (Tags)
Replace placeholder tags (lines ~170-190):
```html
<span class="skill-tag">[Soft Skill 1]</span>
```

### 4. Education Section

For each education entry (lines ~200-230), replace:
- `[DEGREE NAME]` - e.g., "Bachelor of Science in Computer Science"
- `[START DATE] - [END DATE]` - e.g., "2018 - 2022"
- `[INSTITUTION NAME]` - e.g., "University of Technology"
- `[BRIEF DESCRIPTION]` - Describe your degree, key courses, achievements, GPA

**To add more entries:** Copy the entire `<article class="timeline-item">` block and paste before the closing `</div>` of the timeline.

### 5. Work Experience Section

For each experience entry (lines ~250-290), replace:
- `[JOB TITLE]` - e.g., "Senior Frontend Developer"
- `[START DATE] - [END DATE or Present]` - e.g., "2020 - Present"
- `[COMPANY NAME]` - e.g., "Tech Company Inc."
- `[KEY RESPONSIBILITY OR ACHIEVEMENT]` - List your main responsibilities and achievements

**To add more entries:** Copy the entire `<article class="timeline-item">` block.

### 6. Projects Section

For each project (lines ~320-360), replace:
- `[Project Name 1]` - Your project name
- `[Brief description...]` - Project description, technologies, features
- `[Technology 1]`, `[Technology 2]` - Technologies used
- Update `href="#"` with actual project URLs
- Replace `project-placeholder.jpg` with actual project screenshots

**To add more projects:** Copy the entire `<article class="project-card">` block.

### 7. Certifications Section (Optional)

For each certification (lines ~380-400), replace:
- `[Certification Name 1]` - Certification title
- `[Issuing Organization]` - Who issued it
- `[Date Earned]` - When you earned it
- Update `href="#"` with certificate verification link

**To remove this section:** Delete the entire `<section id="certifications">` block.

### 8. Profile Image

1. Place your professional photo in `assets/images/`
2. Name it `profile-placeholder.jpg` (or update the filename in HTML line ~52)
3. Recommended size: 400x400px (square), optimized for web
4. Formats: JPG, PNG, or WebP

### 9. Color Scheme

The CSS includes 5 professional color scheme options. To change:

1. Open `styles.css`
2. Go to lines 5-50 (CSS Variables section)
3. Uncomment one of the color scheme options:
   - **Option 1**: Blue Professional (Default - currently active)
   - **Option 2**: Teal Professional
   - **Option 3**: Purple Professional
   - **Option 4**: Green Professional
   - **Option 5**: Red Professional

Or create your own by modifying the `--primary-color`, `--secondary-color`, and `--accent-color` variables.

### 10. Typography

The website uses:
- **Headings**: Playfair Display (elegant serif)
- **Body**: Inter (modern sans-serif)

To change fonts, update the Google Fonts link in `index.html` (line ~28) and CSS variables in `styles.css` (lines 30-31).

### 11. Download CV Button

To enable the download CV functionality:

1. Create a PDF version of your CV
2. Place it in `assets/files/your-cv.pdf` (create the `files` folder)
3. Update the JavaScript (line ~550 in `index.html`):
   ```javascript
   window.open('assets/files/your-cv.pdf', '_blank');
   ```

### 12. Contact Form Integration

The contact form currently shows an alert. To make it functional, integrate with a form service:

**Option 1: Formspree (Free)**
1. Sign up at [formspree.io](https://formspree.io)
2. Get your form endpoint
3. Update the JavaScript (line ~520 in `index.html`):
   ```javascript
   const formData = new FormData(contactForm);
   fetch('https://formspree.io/f/YOUR_FORM_ID', {
       method: 'POST',
       body: formData
   }).then(() => {
       alert('Thank you for your message! I will get back to you soon.');
       contactForm.reset();
   });
   ```

**Option 2: Netlify Forms**
- Deploy to Netlify and add `netlify` attribute to the form tag

**Option 3: EmailJS**
- Use EmailJS service for client-side email sending

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## ⚡ Performance Tips

1. **Optimize Images**: 
   - Use tools like [TinyPNG](https://tinypng.com) or [ImageOptim](https://imageoptim.com)
   - Convert to WebP format for better compression
   - Recommended sizes:
     - Profile image: 400x400px
     - Project images: 1200x675px (16:9 aspect ratio)

2. **Minify CSS**: 
   - Use CSS minifiers for production
   - Consider using a build tool like Vite or Webpack

3. **Lazy Loading**: 
   - Images already have `loading="lazy"` attribute
   - This improves initial page load time

4. **CDN Optimization**: 
   - Font Awesome is loaded from CDN
   - Consider self-hosting for better performance and privacy

## 🔧 Technical Details

- **HTML5**: Semantic, valid markup with proper structure
- **CSS3**: Modern features with fallbacks, CSS custom properties
- **JavaScript**: Vanilla JS (no frameworks) for better performance
- **Responsive Breakpoints**: 
  - Mobile: 480px
  - Tablet: 768px
  - Desktop: 1200px+
- **Accessibility**: 
  - ARIA labels throughout
  - Semantic HTML5 elements
  - Keyboard navigation support
  - Screen reader friendly
  - WCAG 2.1 AA compliant
- **SEO**: 
  - Meta tags (description, keywords, author)
  - Open Graph tags for social sharing
  - Twitter Card support
  - JSON-LD structured data (Person schema)

## 🎯 Features Breakdown

### Navigation
- Fixed/sticky navigation bar
- Smooth scroll to sections
- Active link highlighting on scroll
- Mobile hamburger menu
- Accessible keyboard navigation

### Hero Section
- Professional profile image
- Animated introduction
- Social media links
- Call-to-action buttons
- Smooth scroll indicator

### Sections
- **About Me**: Personal introduction (3 paragraphs)
- **Contact Info**: Quick contact card grid
- **Skills**: Progress bars and skill tags
- **Education**: Timeline layout
- **Experience**: Chronological timeline
- **Projects**: Portfolio grid with hover effects
- **Certifications**: Credential showcase
- **Contact Form**: Functional contact form

### Interactive Elements
- Smooth scrolling navigation
- Back to top button
- Dark mode toggle
- Hover effects on cards
- Animated skill progress bars
- Project overlay effects

## 📝 Code Quality

- **Clean Code**: Well-formatted, properly indented
- **Comments**: Clear explanations for customizable sections
- **Modularity**: Organized CSS with logical sections
- **Consistency**: Uniform naming conventions (kebab-case)
- **Documentation**: Inline comments for complex sections

## 🐛 Troubleshooting

### Images Not Showing
- Check file paths are correct (case-sensitive on some servers)
- Ensure images are in the `assets/images/` folder
- Verify image filenames match exactly (including extensions)

### GitHub Pages Not Updating
- Clear browser cache
- Wait 5-10 minutes for GitHub to rebuild
- Check repository settings → Pages for deployment status
- Verify `index.html` is in the root directory

### Dark Mode Not Working
- Check browser console for JavaScript errors
- Ensure JavaScript is enabled
- Verify localStorage is available

### Form Not Submitting
- Check browser console for errors
- Verify form service integration (Formspree, etc.)
- Ensure network requests aren't blocked

## 📄 License

This project is open source and available for personal and commercial use. Feel free to customize it for your needs!

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you make improvements, consider sharing them back to the community!

## 📧 Support

For issues or questions:
1. Check this README for common solutions
2. Review the code comments for customization points
3. Open an issue on GitHub if you find bugs

## ✅ Pre-Deployment Checklist

Before deploying, make sure you've:

- [ ] Replaced all `[YOUR...]` placeholders with your information
- [ ] Added your profile image
- [ ] Updated all social media links
- [ ] Filled in the About Me section (3 paragraphs)
- [ ] Added your education entries
- [ ] Added your work experience entries
- [ ] Added your skills (technical, soft, tools)
- [ ] Added your projects with images
- [ ] Updated contact information throughout
- [ ] Tested the contact form (or integrated a form service)
- [ ] Tested on mobile devices
- [ ] Verified all links work
- [ ] Optimized images for web
- [ ] Tested dark mode toggle
- [ ] Checked accessibility (keyboard navigation, screen reader)

## 🎉 You're Ready!

Once you've completed the customization checklist, your professional CV website is ready to deploy to GitHub Pages!

---

**Built with ❤️ for professional presentation**

*Remember: A great CV website is one that accurately represents you and your work. Take time to craft compelling content that showcases your unique value proposition.*
