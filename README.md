# Vinay Kumar Deekonda - Portfolio Website

A modern, responsive portfolio website showcasing my backend development skills and experience.

## 🚀 Features

- **Modern Design**: Clean, professional design with dark theme and accent colors
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Animations**: Engaging scroll animations and hover effects
- **Single File**: Everything contained in one HTML file for easy deployment
- **Fast Loading**: Optimized performance with minimal dependencies
- **Updated Stats**: Reflects 8.05 CGPA across 5 completed semesters (6th semester result pending)

## 📁 Project Structure

```
portfolio/
├── index.html          # Main portfolio page (single file)
└── README.md          # This file
```

## 🌐 Deploying to GitHub Pages

### Step 1: Create a New Repository

1. Go to [GitHub](https://github.com) and log in to your account
2. Click the "+" icon in the top right corner and select "New repository"
3. Name your repository: `vinaykumardeekonda.github.io` (or any name you prefer)
4. Make sure it's set to **Public**
5. **Do NOT** initialize with README, .gitignore, or license (we'll add our own files)
6. Click "Create repository"

### Step 2: Upload Your Portfolio

#### Option A: Using GitHub Web Interface (Easiest)

1. In your new repository, click "uploading an existing file"
2. Drag and drop both `index.html` and `README.md` files
3. Add a commit message like "Initial portfolio upload"
4. Click "Commit changes"

#### Option B: Using Git Command Line

```bash
# Navigate to your project folder
cd path/to/your/portfolio

# Initialize git repository
git init

# Add your files
git add index.html README.md

# Commit your files
git commit -m "Initial portfolio upload"

# Add your GitHub repository as remote
git remote add origin https://github.com/vinaykumardeekonda/vinaykumardeekonda.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" (top right)
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Under "Branch", select "main" and "/ (root)"
6. Click "Save"

### Step 4: Access Your Live Website

After a few minutes, your website will be live at:
- If you named your repo `vinaykumardeekonda.github.io`: https://vinaykumardeekonda.github.io
- If you used a different name: https://vinaykumardeekonda.github.io/repository-name

## 🎨 Customization

### Updating Content

All content is in `index.html`. You can update:

- **Personal Information**: Update name, email, phone, GitHub, LinkedIn links
- **About Section**: Modify the about text and stats
- **Skills**: Add or remove skills in the skills section
- **Experience**: Update work experience details
- **Projects**: Add new projects or modify existing ones
- **Education**: Update educational background

### Changing Colors

The portfolio uses CSS custom properties (variables) for easy color customization. 
Find these in the `:root` section of the CSS:

```css
:root {
    --bg-primary: #0a0e27;        /* Main background */
    --bg-secondary: #151b3d;      /* Secondary background */
    --accent-primary: #00d9ff;    /* Main accent color */
    --accent-secondary: #7c3aed;  /* Secondary accent */
    --text-primary: #e8eaf0;      /* Main text color */
    --text-secondary: #9ca3bc;    /* Secondary text */
}
```

Simply change these hex values to your preferred colors!

## 📱 Sections Included

1. **Hero Section**: Eye-catching introduction with name and title
2. **About**: Personal introduction and key statistics
3. **Skills**: Technical skills organized by category
4. **Experience**: Professional work experience
5. **Projects**: Showcase of projects with descriptions
6. **Education**: Academic background
7. **Contact**: Multiple ways to get in touch
8. **Footer**: Social links and copyright

## 🔧 Technologies Used

- HTML5
- CSS3 (with modern features like CSS Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (no frameworks required)
- Google Fonts (DM Sans and Space Mono)

## 📝 License

Feel free to use this template for your own portfolio. Just remember to:
- Update all personal information
- Add your own projects and experiences
- Customize colors and content to match your brand

## 🤝 Need Help?

If you encounter any issues:
1. Make sure your repository is public
2. Ensure the file is named exactly `index.html`
3. Wait a few minutes after enabling GitHub Pages
4. Check the "Actions" tab for any deployment errors

## 🌟 Tips for Success

- **Keep it Updated**: Regularly update with new projects and skills
- **Add Your Projects**: Link to your GitHub repositories
- **Professional Email**: Use a professional email address
- **LinkedIn**: Keep your LinkedIn profile updated and linked
- **Resume**: Consider adding a downloadable PDF resume

## 📈 Future Enhancements

Consider adding:
- Blog section for technical articles
- Dark/light mode toggle
- Contact form functionality
- More interactive animations
- Project screenshots or demos
- Testimonials section

---

**Built with 💙 by Vinay Kumar Deekonda**

*Last Updated: April 2026*
