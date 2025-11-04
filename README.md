# AWS Community Day Event Template

A professional, ready-to-use website template for organizing AWS Community Day events. This template provides a complete single-page website with all essential sections needed to promote and manage a community event.

## 🌟 Features

- **Responsive Design**: Mobile-first approach with custom CSS (minimal Bootstrap usage)
- **Complete Event Sections**:
  - Hero section with event details
  - Speaker profiles with photos and LinkedIn links
  - Talks and Workshops schedules with timeline view
  - Sponsor tiers (Diamond, Gold, Media Partners)
  - Organizing team profiles
  - Ticket sales integration
  - Location map integration
- **Modern UI**: Clean, professional design with custom CSS animations
- **Easy Deployment**: GitHub Actions workflow for automatic S3 deployment
- **Analytics Ready**: Google Analytics integration included
- **SEO Optimized**: Proper meta tags and semantic HTML

## 🚀 Quick Start

### Using as Template

1. **Create a new repository from this template**
   ```bash
   # Click "Use this template" on GitHub, or clone directly:
   git clone https://github.com/YOUR-USERNAME/aws_community_day.git my-community-event
   cd my-community-event
   ```

2. **Customize the content**
   - See [TEMPLATE_SETUP.md](./TEMPLATE_SETUP.md) for detailed customization guide
   - Update event details, speakers, schedule, sponsors, and team members

3. **Test locally**
   ```bash
   # Simply open index.html in your browser
   open index.html
   # Or use a local server:
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

4. **Deploy**
   - Set up GitHub Actions secrets for AWS deployment
   - Push to main branch for automatic deployment

## 📋 Prerequisites

- Git
- Text editor (VS Code, Sublime Text, etc.)
- (Optional) AWS account for S3 hosting
- (Optional) Google Analytics account for tracking

## 📁 Project Structure

```
aws_community_day/
├── index.html              # Main HTML file with all content
├── styles.css              # Custom styles and animations
├── assets/
│   └── img/               # All images (logos, speakers, backgrounds)
├── .github/
│   └── workflows/
│       └── static.yml     # GitHub Actions deployment workflow
├── .gitignore
├── README.md              # This file
└── TEMPLATE_SETUP.md      # Detailed customization guide
```

## 🎨 Customization Overview

### Essential Updates

1. **Event Information** (index.html)
   - Event name and title
   - Date and location
   - Event description

2. **Speakers** (index.html + assets/img/)
   - Add/remove speaker profiles
   - Upload speaker photos
   - Update LinkedIn links

3. **Schedule** (index.html)
   - Update talks timeline
   - Update workshops timeline
   - Adjust times and dates

4. **Sponsors** (index.html + assets/img/)
   - Add sponsor logos
   - Update sponsor tiers
   - Customize sponsorship CTA

5. **Team** (index.html + assets/img/)
   - Add organizing team members
   - Upload team photos
   - Update roles and links

6. **Tickets** (index.html)
   - Update ticket types and prices
   - Configure ticketing platform links
   - Adjust early bird dates

7. **Branding** (assets/img/ + styles.css)
   - Replace logo
   - Update color scheme
   - Customize backgrounds

### Advanced Customization

See [TEMPLATE_SETUP.md](./TEMPLATE_SETUP.md) for detailed instructions on:
- Changing color schemes
- Modifying layouts
- Adding new sections
- Integrating with different ticketing platforms
- SEO optimization
- Analytics setup

## 🚀 Deployment

### GitHub Pages (Free)

1. Go to repository Settings → Pages
2. Select "Deploy from a branch"
3. Choose `main` branch and `/root` folder
4. Your site will be available at `https://YOUR-USERNAME.github.io/REPO-NAME/`

### AWS S3 (Current Setup)

This template includes a GitHub Actions workflow for automatic S3 deployment:

1. **Create an S3 bucket**
   ```bash
   aws s3 mb s3://your-event-domain.com
   aws s3 website s3://your-event-domain.com --index-document index.html
   ```

2. **Configure bucket policy for public access**

3. **Set GitHub Secrets**
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`

4. **Update workflow file** (`.github/workflows/static.yml`)
   ```yaml
   DEPLOY_DOMAIN="your-event-domain.com"
   ```

5. **Push to main branch** - Automatic deployment!

### Other Hosting Options

- **Netlify**: Drag and drop the project folder
- **Vercel**: Import from GitHub
- **Cloudflare Pages**: Connect repository
- **Traditional Hosting**: Upload files via FTP

## 🔧 Configuration

### Analytics

Update Google Analytics ID in `index.html` (line 48):
```javascript
gtag('config', 'YOUR-GA-ID');
```

### Map Integration

The template uses Yandex Maps. To change to Google Maps:

1. Get Google Maps embed code
2. Replace the Yandex Maps script in the Location section (line 759-764)

### Ticketing Platform

Default integration is with Sxodim. To use another platform:

1. Update ticket purchase links in `index.html`
2. Adjust ticket section HTML if needed

## 🎯 Best Practices

1. **Images**:
   - Use WebP format for better performance
   - Optimize images before uploading (use tools like TinyPNG)
   - Keep speaker/team photos consistent in size (approx. 300x300px)

2. **Content**:
   - Keep speaker/talk descriptions concise
   - Use consistent formatting
   - Test all external links before launch

3. **Testing**:
   - Test on multiple devices (mobile, tablet, desktop)
   - Check all links and forms
   - Validate HTML and CSS

4. **Performance**:
   - Minimize CSS if adding custom styles
   - Lazy load images if adding many photos
   - Keep the page under 3MB total size

## 🌍 Language Support

The current template is in Russian. To change language:

1. Update all text content in `index.html`
2. Update `lang` attribute in `<html>` tag (line 2)
3. Consider adding multilingual support if needed

## 🤝 Contributing

Improvements and suggestions are welcome! Please feel free to:
- Open issues for bugs or feature requests
- Submit pull requests with improvements
- Share your event website built with this template

## 📄 License

This template is open source and available for use by AWS Community organizers worldwide.

## 🆘 Support

For questions or issues:
1. Check the [TEMPLATE_SETUP.md](./TEMPLATE_SETUP.md) guide
2. Open an issue in this repository
3. Contact the AWS Community team

## 🎉 Examples

Events using this template:
- AWS Community Day Central Asia 2023 (Original)

*Built your event with this template? Let us know!*

## 📝 Credits

Created by the AWS Community Day Central Asia organizing team.

Special thanks to all contributors and the AWS Community for their support.

---

**Ready to get started?** Follow the [TEMPLATE_SETUP.md](./TEMPLATE_SETUP.md) guide for step-by-step instructions!
