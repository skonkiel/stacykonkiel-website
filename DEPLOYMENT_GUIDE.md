# Deployment Guide for stacykonkiel.org

## 📋 Overview

Your new website is ready to deploy! This guide will walk you through the steps to get it live on Netlify with your custom domain.

## ✅ What's Been Created

Your new website directory: `/Users/sk/Desktop/stacykonkiel-website/`

**Files:**
- ✅ `index.html` - Main page with bio and portfolio
- ✅ `css/style.css` - Modern card-based design
- ✅ `images/avatar.jpg` - Your profile photo
- ✅ `netlify.toml` - Netlify configuration
- ✅ `.gitignore` - Git ignore rules
- ✅ `README.md` - Documentation
- ✅ Git repository initialized and committed

## 🚀 Next Steps to Deploy

### Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `stacykonkiel-website`
3. Description: "Simple personal website for stacykonkiel.org"
4. Keep it **Public** (required for free Netlify)
5. **Do NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

### Step 2: Push to GitHub

Run these commands in your terminal:

```bash
cd /Users/sk/Desktop/stacykonkiel-website

# Add GitHub as remote
git remote add origin git@github.com:skonkiel/stacykonkiel-website.git

# Push to GitHub
git push -u origin main
```

### Step 3: Deploy to Netlify

1. Go to https://app.netlify.com/
2. Click "Add new site" → "Import an existing project"
3. Click "Deploy with GitHub"
4. Authorize Netlify to access your GitHub account (if needed)
5. Select the `stacykonkiel-website` repository
6. Netlify will auto-detect settings from `netlify.toml`:
   - Build command: (none needed)
   - Publish directory: `.` (root)
7. Click "Deploy site"
8. Wait 30-60 seconds for deployment to complete

### Step 4: Configure Custom Domain

1. In Netlify dashboard, click "Domain settings"
2. Click "Add custom domain"
3. Enter: `stacykonkiel.org`
4. Click "Verify" and "Add domain"
5. Netlify will show you DNS configuration instructions

### Step 5: Update DNS Records

Go to your domain registrar (where you bought stacykonkiel.org) and update DNS:

**Option A: Using Netlify DNS (Recommended)**
- Point nameservers to Netlify's DNS servers (shown in Netlify dashboard)
- Netlify handles everything automatically

**Option B: Using Your Current DNS Provider**

Add these records:

```
Type: A
Name: @ (or leave blank for root domain)
Value: 75.2.60.5

Type: CNAME  
Name: www
Value: [your-site-name].netlify.app
```

### Step 6: Enable HTTPS

1. In Netlify dashboard, go to "Domain settings" → "HTTPS"
2. Click "Verify DNS configuration"
3. Once verified, click "Provision certificate"
4. Wait 1-2 minutes for SSL certificate to be issued
5. Enable "Force HTTPS" (redirects HTTP to HTTPS)

## ✨ You're Live!

Your site will be live at:
- https://stacykonkiel.org
- https://www.stacykonkiel.org (redirects to apex domain)

## 🔄 Making Updates

To update your website:

```bash
cd /Users/sk/Desktop/stacykonkiel-website

# Edit files (index.html, css/style.css, etc.)

# Commit changes
git add .
git commit -m "Update content"

# Push to GitHub
git push

# Netlify automatically deploys in 1-2 minutes!
```

## 🗂️ Cleaning Up Old Directories

Once your new site is live and working, you can archive the old directories:

```bash
# Create archive directory
mkdir -p /Users/sk/Desktop/website-archive

# Move old directories
mv /Users/sk/Desktop/website-source\ copy /Users/sk/Desktop/website-archive/
mv /Users/sk/Desktop/skonkiel.github.io /Users/sk/Desktop/website-archive/
mv /Users/sk/Desktop/website_update /Users/sk/Desktop/website-archive/
mv /Users/sk/Desktop/website /Users/sk/Desktop/website-archive/
```

## 📝 Summary of Your Setup

**Source Code (INPUT):**
- Directory: `/Users/sk/Desktop/stacykonkiel-website/`
- Git repo: `git@github.com:skonkiel/stacykonkiel-website.git`
- Branch: `main`

**Deployment (OUTPUT):**
- Platform: Netlify
- Domain: https://stacykonkiel.org
- Auto-deploy: Enabled (pushes to `main` branch deploy automatically)

**Benefits:**
- ✅ No build process or dependencies
- ✅ Pure HTML/CSS (works forever)
- ✅ Free hosting on Netlify
- ✅ Automatic HTTPS
- ✅ Auto-deploy on git push
- ✅ Zero maintenance required

## 🆘 Troubleshooting

**DNS not propagating?**
- DNS changes can take 24-48 hours to propagate globally
- Check status: https://www.whatsmydns.net/#A/stacykonkiel.org

**Site not updating after push?**
- Check Netlify dashboard for deployment status
- Look for build errors in deploy logs

**Need help?**
- Netlify docs: https://docs.netlify.com/
- Netlify support: https://www.netlify.com/support/

---

**Ready to deploy?** Follow the steps above and your site will be live! 🎉
