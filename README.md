# Stacy Konkiel - Personal Website

A simple, low-maintenance personal website built with pure HTML and CSS. No frameworks, no build process, no dependencies.

## 🌐 Live Site

**https://stacykonkiel.org**

## 📁 Project Structure

```
stacykonkiel-website/
├── index.html          # Main page with bio and portfolio
├── css/
│   └── style.css       # All styles (minimal academic design)
├── images/
│   └── avatar.jpg      # Profile photo
├── netlify.toml        # Netlify deployment configuration
└── README.md           # This file
```

## 🎨 Design

Minimal academic design featuring:
- Clean, text-focused layout
- Serif typography (Georgia) for scholarly aesthetic
- Centered single-column layout (max-width 800px)
- Traditional academic styling with subtle borders
- Project status badges (Active/Archived)
- Professional and timeless appearance

## 🚀 Deployment

### Netlify Setup

1. **Push to GitHub:**
   ```bash
   cd stacykonkiel-website
   git init
   git add .
   git commit -m "Initial commit: Simple personal website"
   git branch -M main
   git remote add origin git@github.com:skonkiel/stacykonkiel-website.git
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [netlify.com](https://netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Choose GitHub and select `stacykonkiel-website` repository
   - Netlify will auto-detect the `netlify.toml` configuration
   - Click "Deploy site"

3. **Configure Custom Domain:**
   - In Netlify dashboard, go to "Domain settings"
   - Click "Add custom domain"
   - Enter `stacykonkiel.org`
   - Follow instructions to update DNS records at your domain registrar
   - Enable HTTPS (automatic with Netlify)

### DNS Configuration

Point your domain to Netlify by adding these records at your domain registrar:

```
Type: A
Name: @
Value: 75.2.60.5

Type: CNAME
Name: www
Value: [your-site-name].netlify.app
```

## ✏️ Making Updates

### Update Content

1. Edit `index.html` directly
2. Commit and push changes:
   ```bash
   git add index.html
   git commit -m "Update content"
   git push
   ```
3. Netlify automatically deploys changes (usually within 1-2 minutes)

### Update Styles

1. Edit `css/style.css`
2. Commit and push changes
3. Changes deploy automatically

### Add/Update Photo

1. Replace `images/avatar.jpg` with your new photo
2. Recommended size: 300x300px or larger (square)
3. Commit and push

## 🔧 Local Development

No build process needed! Just open `index.html` in your browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Use Python's built-in server
python3 -m http.server 8000
# Then visit http://localhost:8000

# Option 3: Use PHP's built-in server
php -S localhost:8000
```

## 📝 Content Sections

### About Section
- Bio paragraph
- Links to HuMetricsHSS and Metrics Toolkit
- Interests list (data engineering, NLP, climate justice, public good)

### Portfolio Section
Three featured projects:
1. **Metrics Toolkit** - Research metrics guidance
2. **HuMetricsHSS** - Humanities research evaluation
3. **Minnesota Wind Power** - Tableau dashboard

### Footer
Social links:
- Email: hello@stacykonkiel.org
- LinkedIn
- Twitter
- GitHub
- ORCID

## 🎯 Benefits of This Approach

✅ **Zero maintenance** - No dependencies to update  
✅ **Fast loading** - Pure HTML/CSS, no JavaScript  
✅ **Easy to edit** - Just HTML and CSS  
✅ **Free hosting** - Netlify free tier  
✅ **Automatic HTTPS** - Included with Netlify  
✅ **Auto-deploy** - Push to GitHub → live in seconds  
✅ **Works forever** - No framework deprecation  

## 📱 Browser Support

Works in all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

© 2026 Stacy Konkiel. All rights reserved.

---

## 🗂️ Migrating from Old Sites

This site consolidates content from:
- `website-source copy/` (Hugo/Wowchemy source)
- `skonkiel.github.io/` (GitHub Pages output)
- `website_update/` (Astro migration attempt)

Once this site is live, you can archive those directories.
