# AWS Community Day Template - Setup Guide

This comprehensive guide will walk you through customizing this template for your AWS Community Day event.

## Table of Contents

1. [Initial Setup](#initial-setup)
2. [Basic Configuration](#basic-configuration)
3. [Content Customization](#content-customization)
4. [Styling & Branding](#styling--branding)
5. [Deployment Setup](#deployment-setup)
6. [Testing & Launch](#testing--launch)

## Initial Setup

### 1. Clone or Fork the Repository

```bash
# Using GitHub's "Use this template" button (recommended)
# OR clone directly:
git clone https://github.com/YOUR-USERNAME/aws_community_day.git my-event-name
cd my-event-name
```

### 2. Set Up Your Local Environment

```bash
# Remove the original git history (optional)
rm -rf .git
git init
git add .
git commit -m "Initial commit from template"

# Add your remote
git remote add origin https://github.com/YOUR-USERNAME/your-event-repo.git
git push -u origin main
```

### 3. Project Structure Overview

```
index.html          # Main content file - YOU WILL EDIT THIS MOST
styles.css          # Custom styles - Edit for branding
assets/img/         # All images - Replace with your assets
.github/workflows/  # Deployment automation
```

## Basic Configuration

### Step 1: Update Event Metadata

Open `index.html` and update:

**Lines 11-12**: Page title and description
```html
<title>Your Event Name</title>
<meta name="description" content="Your event description" />
```

**Lines 36-49**: Google Analytics (optional)
```html
<!-- Replace with your GA tracking ID or remove if not using -->
gtag('config', 'YOUR-GA-TRACKING-ID');
```

**Line 2**: Language
```html
<html lang="en"> <!-- Change 'ru' to your language code -->
```

### Step 2: Update Logo and Branding

1. **Replace the logo**:
   ```bash
   # Add your logo to assets/img/
   # Recommended size: 500px width, transparent background
   cp your-logo.webp assets/img/event-logo.webp
   ```

2. **Update logo references** in `index.html`:
   - Line 55-59: Header logo
   - Line 79-84: Hero section logo
   ```html
   <img src="./assets/img/event-logo.webp" alt="Your Event Name" />
   ```

### Step 3: Update Hero Section (Introduction)

**Lines 76-96**: Main event information

```html
<section id="intro">
    <!-- ... -->
    <div class="info-description">
        <p>
            <strong>Your Event Name</strong> - Brief description of your event
        </p>
        <p>City Name</p>
        <p>Date Range, Year, Venue Name</p>
        <a href="#tickets" class="btn bay-ticket">Buy Ticket</a>
    </div>
</section>
```

## Content Customization

### Speakers Section (Lines 98-266)

#### Adding a Speaker

Copy this template for each speaker:

```html
<div class="speaker">
    <div class="speaker-img">
        <img
            class="avatar"
            src="./assets/img/speaker-name.webp"
            alt="Speaker Full Name"
        />
    </div>
    <div class="speaker-info">
        <a
            class="speaker-title"
            href="https://www.linkedin.com/in/username/"
            target="_blank"
            ><span>First</span> Last Name</a
        >
        <p>Job Title</p>
        <p>Company or Achievement</p>
    </div>
</div>
```

#### Speaker Image Guidelines

1. **Size**: 300x300px minimum
2. **Format**: WebP (use https://squoosh.app for conversion)
3. **Style**: Professional headshot, preferably square crop
4. **Naming**: Use lowercase, hyphens: `firstname-lastname.webp`

#### Removing a Speaker

Simply delete the entire `<div class="speaker">...</div>` block.

### Schedule Section (Lines 274-471)

#### Talks Timeline (Lines 275-425)

Each timeline item follows this structure:

```html
<li class="timeline-item">
    <div class="timeline-info">
        <span>Month Day<br />HH:MM - HH:MM</span>
    </div>
    <div class="timeline-marker"></div>
    <div class="timeline-content">
        <h3 class="timeline-title">Talk Title</h3>
        <p class="timeline-author">Speaker Name</p>
        <p class="timeline-position">Speaker Title/Company</p>
    </div>
</li>
```

**For breaks** (registration, lunch, coffee):
```html
<li class="timeline-item">
    <div class="timeline-info">
        <span>Month Day<br />HH:MM - HH:MM</span>
    </div>
    <div class="timeline-marker"></div>
    <div class="timeline-content">
        <h3 class="timeline-title">Break Type</h3>
    </div>
</li>
```

#### Workshops Timeline (Lines 427-470)

Same structure as talks. Copy/paste timeline items as needed.

### Sponsors Section (Lines 473-527)

#### Sponsor Tiers

The template includes three tiers:
- **Diamond** (Line 477-482)
- **Gold** (Line 484-489)
- **Supported By** (Line 506-515)
- **Media Partners** (Line 517-525)

#### Adding a Sponsor

```html
<h3 class="section-subtitle">Tier Name</h3>
<div class="flex-wrap-container">
    <a href="https://sponsor-website.com/" target="_blank">
        <img src="./assets/img/sponsor-logo.svg" height="70px" />
    </a>
</div>
```

**Logo Guidelines**:
- Use SVG or PNG with transparent background
- Optimize file size
- Height should be between 50px-120px depending on tier

#### Sponsor Call-to-Action (Lines 491-504)

Update the form link and text:
```html
<a href="YOUR_SPONSOR_FORM_URL" class="btn" target="_blank">
    Become a Sponsor
</a>
```

### Organizing Team Section (Lines 529-695)

#### Team Member Structure

```html
<div class="member">
    <div class="member-img">
        <img
            class="avatar"
            src="./assets/img/member-name.webp"
            alt="Member Full Name"
        />
    </div>
    <div class="member-info">
        <a
            class="member-title"
            href="https://www.linkedin.com/in/username/"
            target="_blank"
            >Full Name</a
        >
        <p>Role or Job Title</p>
        <p>Organization</p>
    </div>
</div>
```

**Same image guidelines as speakers.**

### Tickets Section (Lines 697-752)

#### Ticket Types

Each ticket type has this structure:

```html
<div class="ticket ticket__CLASS-NAME">
    <div class="ticket-title-container">
        <h3 class="ticket-title">TICKET<br />NAME</h3>
    </div>

    <p class="ticket-sum">PRICE CURRENCY</p>
    <div class="ticket-end">
        <p>Until Date</p>
    </div>

    <a
        href="TICKETING_PLATFORM_URL"
        target="_blank"
        class="btn bay-ticket"
        >Buy</a
    >
</div>
```

**Ticket Classes** (for styling):
- `ticket__supper-early-bird` - Special early pricing
- `ticket__early-bird` - Early bird pricing
- `ticket` - Standard pricing

**To disable a ticket**:
```html
<div class="btn bay-ticket bay-ticket__disabled">Buy</div>
```

#### Update Disclaimer Text (Lines 746-750)

Customize the explanation about ticket sales.

### Location Section (Lines 754-766)

#### Using Yandex Maps (Current)

Update the map constructor URL on line 763:
```html
src="https://api-maps.yandex.ru/services/constructor/1.0/js/?um=YOUR_MAP_ID"
```

Create your map at: https://yandex.com/map-constructor/

#### Switching to Google Maps

Replace lines 759-764 with:
```html
<iframe
    src="https://www.google.com/maps/embed?pb=YOUR_EMBED_CODE"
    width="100%"
    height="500"
    style="border:0;"
    allowfullscreen=""
    loading="lazy"
></iframe>
```

Get embed code at: https://www.google.com/maps

#### Switching to OpenStreetMap

```html
<iframe
    width="100%"
    height="500"
    frameborder="0"
    scrolling="no"
    marginheight="0"
    marginwidth="0"
    src="https://www.openstreetmap.org/export/embed.html?bbox=COORDINATES&layer=mapnik"
></iframe>
```

### Navigation Menu (Lines 61-72)

Update menu items to match your sections:

```html
<ul id="menu">
    <li><a href="#speakers">Speakers</a></li>
    <li><a href="#talks">Talks</a></li>
    <li><a href="#workshops">Workshops</a></li>
    <li><a href="#sponsors">Sponsors</a></li>
    <li><a href="#organizing-team">Team</a></li>
    <li><a href="#location">Location</a></li>
    <li><a href="#tickets" class="menu-bay-tickets">Tickets</a></li>
</ul>
```

## Styling & Branding

### Color Scheme Customization

Open `styles.css` and update these CSS variables (if you add them):

**Primary Colors** - Search for these hex codes and replace:
- Orange/Brand Color: `#ff9900` → Your primary color
- Text Color: `#232f3e` → Your dark text color
- Light Background: `#f3f3f3` → Your light background

**Key sections to customize**:

1. **Buttons** (search for `.btn`):
```css
.btn {
    background: #YOUR_COLOR;
    color: #FFFFFF;
}
```

2. **Headers** (search for `.header`):
```css
.header {
    background: #YOUR_COLOR;
}
```

3. **Section Backgrounds** (search for `.section`):
```css
.section {
    background: #YOUR_COLOR;
}
```

### Custom Fonts

The template uses JetBrains Mono. To change:

1. **Find a Google Font**: https://fonts.google.com
2. **Update lines 13-31** in `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font:wght@400;600;800&display=swap" rel="stylesheet" />
```
3. **Update `styles.css`** - search for `font-family`:
```css
body {
    font-family: 'Your Font', sans-serif;
}
```

### Background Images

Replace these files in `assets/img/`:
- `bg-pattern-*.webp` - Background patterns
- `intro_bg.webp` - Hero section background
- `cloud.svg` - Cloud decoration

## Deployment Setup

### Option 1: GitHub Pages (Easiest)

1. **Go to repository Settings → Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main`, folder: `/ (root)`
4. **Save**
5. Your site will be at: `https://USERNAME.github.io/REPO-NAME/`

**Custom Domain**:
1. Add a `CNAME` file with your domain:
   ```bash
   echo "your-domain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```
2. Configure DNS at your domain provider:
   - Add CNAME record pointing to `USERNAME.github.io`
3. Enable HTTPS in GitHub Pages settings

### Option 2: AWS S3 + CloudFront (Recommended for AWS Events)

#### Prerequisites
- AWS Account
- AWS CLI installed and configured

#### Step-by-Step

1. **Create S3 Bucket**:
```bash
# Replace with your domain
DOMAIN="your-event.awscommunity.day"

aws s3 mb s3://$DOMAIN
```

2. **Configure Bucket for Static Hosting**:
```bash
aws s3 website s3://$DOMAIN \
    --index-document index.html \
    --error-document index.html
```

3. **Set Bucket Policy**:
```bash
cat > bucket-policy.json <<EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::$DOMAIN/*"
        }
    ]
}
EOF

aws s3api put-bucket-policy --bucket $DOMAIN --policy file://bucket-policy.json
```

4. **Update GitHub Actions Workflow**:

Edit `.github/workflows/static.yml` line 19:
```yaml
DEPLOY_DOMAIN="your-event.awscommunity.day"
```

5. **Set GitHub Secrets**:
   - Go to repository Settings → Secrets and variables → Actions
   - Add secrets:
     - `AWS_ACCESS_KEY_ID`
     - `AWS_SECRET_ACCESS_KEY`

6. **Push to deploy**:
```bash
git add .
git commit -m "Update deployment settings"
git push origin main
```

#### Optional: Add CloudFront CDN

```bash
# Create CloudFront distribution
aws cloudfront create-distribution \
    --origin-domain-name $DOMAIN.s3-website-REGION.amazonaws.com \
    --default-root-object index.html
```

### Option 3: Netlify (Simplest)

1. **Sign up** at netlify.com
2. **Drag and drop** your project folder
3. **Custom domain** → Add your domain in settings
4. **Auto-deploys** when you push to GitHub

### Option 4: Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd your-project
vercel

# Production deployment
vercel --prod
```

## Testing & Launch

### Pre-Launch Checklist

#### Content Review
- [ ] All speaker names and titles are correct
- [ ] All LinkedIn links work
- [ ] All speaker photos are uploaded and displaying
- [ ] Schedule times and dates are correct
- [ ] Sponsor logos are visible and linked correctly
- [ ] Team member information is accurate
- [ ] Ticket prices and dates are correct
- [ ] Ticket purchase links work
- [ ] Location map shows correct venue

#### Technical Testing
- [ ] Test on Chrome, Firefox, Safari
- [ ] Test on mobile devices (iOS and Android)
- [ ] Test on tablet
- [ ] All images load properly
- [ ] Navigation menu works on mobile
- [ ] All anchor links scroll to correct sections
- [ ] Forms submit correctly
- [ ] External links open in new tabs
- [ ] Page loads in under 3 seconds

#### SEO & Analytics
- [ ] Page title is descriptive
- [ ] Meta description is set
- [ ] Google Analytics is configured (if using)
- [ ] Social media preview works (use https://metatags.io)
- [ ] Favicon is set (optional)

### Testing Tools

1. **Responsiveness**:
   - Browser DevTools (F12 → Toggle Device Toolbar)
   - https://responsivedesignchecker.com

2. **Performance**:
   - https://pagespeed.web.dev
   - Target: 90+ on mobile and desktop

3. **HTML Validation**:
   - https://validator.w3.org

4. **Broken Links**:
   - https://www.deadlinkchecker.com

### Local Testing

```bash
# Simple HTTP server with Python
python3 -m http.server 8000

# Or with Node.js
npx http-server

# Or with PHP
php -S localhost:8000
```

Visit `http://localhost:8000` in your browser.

## Common Issues & Solutions

### Issue: Images not loading

**Solution**: Check file paths are correct and files exist
```bash
# List all images
ls -la assets/img/

# Ensure paths in HTML match filenames exactly
# Paths are case-sensitive!
```

### Issue: Styling looks broken

**Solution**: Check `styles.css` is linked correctly
```html
<!-- Should be on line 32 of index.html -->
<link rel="stylesheet" href="styles.css" />
```

### Issue: Navigation menu doesn't close on mobile

**Solution**: Make sure JavaScript at the bottom of `index.html` (lines 777-801) is intact

### Issue: Map not showing

**Solution**:
- Check if you've updated the map embed code
- Ensure the map service isn't blocked by adblockers
- Check browser console for errors (F12)

### Issue: GitHub Actions deployment failing

**Solution**:
- Verify AWS credentials are set correctly in GitHub Secrets
- Check AWS user has S3 write permissions
- Review workflow logs in Actions tab

## Advanced Customization

### Adding a New Section

1. **Create HTML section**:
```html
<section id="your-section" class="section">
    <div class="container">
        <h2 class="section-title">Your Section Title</h2>
        <!-- Your content -->
    </div>
</section>
```

2. **Add to navigation**:
```html
<li><a href="#your-section">Your Section</a></li>
```

3. **Add custom styles** in `styles.css`:
```css
#your-section {
    /* Your custom styles */
}
```

### Adding a Contact Form

Use a service like Formspree, Netlify Forms, or AWS SES:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <input type="text" name="name" placeholder="Your Name" required>
    <input type="email" name="email" placeholder="Your Email" required>
    <textarea name="message" placeholder="Message" required></textarea>
    <button type="submit" class="btn">Send</button>
</form>
```

### Multi-language Support

For multiple languages, you can:

1. **Simple approach**: Create separate HTML files
   - `index.html` (English)
   - `index-ru.html` (Russian)
   - Add language switcher links

2. **Advanced**: Use a static site generator like Jekyll or Hugo

### Adding Animations

The template includes CSS animations. Add more in `styles.css`:

```css
@keyframes yourAnimation {
    from { opacity: 0; }
    to { opacity: 1; }
}

.your-element {
    animation: yourAnimation 1s ease-in;
}
```

## Support & Resources

### Documentation
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [AWS S3 Static Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)

### Tools
- **Image Optimization**: https://squoosh.app
- **Color Picker**: https://coolors.co
- **Icon Library**: https://fontawesome.com
- **Stock Photos**: https://unsplash.com

### Community
- Open an issue in this repository
- AWS Community Forums
- AWS User Groups

## Next Steps

1. ✅ Complete all customizations above
2. ✅ Test thoroughly on multiple devices
3. ✅ Set up deployment
4. ✅ Announce your event!
5. ✅ Share your success story with the AWS Community

---

**Need help?** Open an issue in the repository or reach out to the AWS Community team.

**Good luck with your event! 🎉**
