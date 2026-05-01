# Design Options for stacykonkiel.org

You now have **three different design options** to choose from for your personal website. All use the same content but with different visual styles.

## 🎨 Design Comparison

### Option 1: Minimal Academic
**File:** `index-option1.html` + `css/style-option1.css`

**Style:** Clean, text-focused, traditional academic aesthetic

**Features:**
- Serif font (Georgia) for a scholarly feel
- Centered layout with max-width 800px
- Simple header with photo and name
- Subtle borders and dividers
- Black text on white background
- Project status badges (Active/Archived)
- Traditional bullet points for interests
- Understated, professional look

**Best for:** Academic/research-focused professionals who prefer a classic, timeless design

**Preview:** Open `index-option1.html` in your browser

---

### Option 2: Modern Card-Based ⭐ (Current Default)
**File:** `index.html` + `css/style.css`

**Style:** Contemporary, visual, card-based layout

**Features:**
- Sans-serif system fonts for modern feel
- Gradient hero section (purple/blue)
- Card-based portfolio with shadows
- Hover effects and animations
- Color accents (blue theme)
- Tag pills for project categories
- Responsive grid layout
- Visual hierarchy with depth

**Best for:** Data professionals who want a modern, engaging design that stands out

**Preview:** Open `index.html` in your browser

---

### Option 3: Split-Screen Professional
**File:** `index-option3.html` + `css/style-option3.css`

**Style:** Bold, asymmetric, magazine-style

**Features:**
- Fixed left sidebar (35% width) with gradient background
- Scrollable right content area (65% width)
- Large, bold typography
- Blue gradient sidebar with white text
- Social links integrated into sidebar
- Accent underlines on headings
- Desktop-optimized (stacks on mobile)
- Magazine/editorial aesthetic

**Best for:** Professionals who want a distinctive, bold design that makes a statement

**Preview:** Open `index-option3.html` in your browser

---

## 📊 Quick Comparison Table

| Feature | Option 1 (Academic) | Option 2 (Card-Based) ⭐ | Option 3 (Split-Screen) |
|---------|-------------------|---------------------|----------------------|
| **Font** | Serif (Georgia) | Sans-serif (System) | Sans-serif (System) |
| **Layout** | Single column | Single column | Two-column split |
| **Color Scheme** | Minimal (B&W) | Colorful (Purple/Blue) | Bold (Blue gradient) |
| **Visual Style** | Traditional | Modern | Magazine |
| **Complexity** | Simple | Medium | Complex |
| **Best Device** | All | All | Desktop-first |
| **Personality** | Scholarly | Friendly | Professional |

---

## 🚀 How to Choose Your Design

### Test Each Design:
```bash
# Open each in your browser to compare
open /Users/sk/Desktop/stacykonkiel-website/index-option1.html
open /Users/sk/Desktop/stacykonkiel-website/index.html
open /Users/sk/Desktop/stacykonkiel-website/index-option3.html
```

### To Use a Different Design:

**If you prefer Option 1 (Minimal Academic):**
```bash
cd /Users/sk/Desktop/stacykonkiel-website
mv index.html index-option2.html
mv index-option1.html index.html
mv css/style.css css/style-option2.css
mv css/style-option1.css css/style.css
```

**If you prefer Option 3 (Split-Screen):**
```bash
cd /Users/sk/Desktop/stacykonkiel-website
mv index.html index-option2.html
mv index-option3.html index.html
mv css/style.css css/style-option2.css
mv css/style-option3.css css/style.css
```

**To keep Option 2 (Current Default):**
No changes needed! It's already set as `index.html`

---

## 💡 Recommendations

**Choose Option 1 if:**
- You work in academia or research
- You prefer timeless, classic design
- You want maximum readability
- You like serif fonts

**Choose Option 2 if:** ⭐ **RECOMMENDED**
- You want a modern, professional look
- You like visual interest and color
- You want good balance of style and simplicity
- You prefer contemporary design trends

**Choose Option 3 if:**
- You want to stand out with bold design
- You primarily expect desktop visitors
- You like editorial/magazine layouts
- You want a distinctive, memorable site

---

## 🔄 Making Changes After Deployment

Once you've chosen and deployed your design, you can always switch later:

1. The unused design files will remain in your repository
2. Simply swap the files as shown above
3. Commit and push to GitHub
4. Netlify will automatically deploy the new design

---

## 📝 All Files Created

**Option 1 (Minimal Academic):**
- `index-option1.html`
- `css/style-option1.css`

**Option 2 (Modern Card-Based):** ⭐ Current Default
- `index.html`
- `css/style.css`

**Option 3 (Split-Screen Professional):**
- `index-option3.html`
- `css/style-option3.css`

**Shared:**
- `images/avatar.jpg`
- `netlify.toml`
- `.gitignore`
- `README.md`
- `DEPLOYMENT_GUIDE.md`

---

**Need help deciding?** Open all three in your browser and see which one feels most "you"! 🎨
