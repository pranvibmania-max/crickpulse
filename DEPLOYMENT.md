# Deployment Guide for CricPulse

## Deploy on Netlify

### Method 1: Drag and Drop (Easiest)
1. Go to [Netlify](https://netlify.com)
2. Sign up or log in with GitHub, GitLab, or Google
3. Drag and drop the `CRICBUZZ` folder directly onto the Netlify dashboard
4. Netlify will automatically deploy your site
5. Your live URL will appear (e.g., `https://cricpulse-your-site.netlify.app`)

### Method 2: Git Integration (Recommended)
1. Push your project to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```
2. Go to [Netlify](https://netlify.com)
3. Click "New site from Git"
4. Authorize GitHub and select your repository
5. Set build settings:
   - Build command: (leave empty for static site)
   - Publish directory: . (current directory)
6. Click "Deploy site"

### Method 3: CLI Deployment
1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```
2. Navigate to your project folder:
   ```bash
   cd CRICBUZZ
   ```
3. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Pre-Deployment Checklist

✅ All links are functional
✅ Images load correctly
✅ Videos play properly
✅ Site is responsive on mobile
✅ Meta tags are in place
✅ Footer is professional
✅ No console errors
✅ Page load time is optimized

## After Deployment

1. Test the live URL in different browsers
2. Check mobile responsiveness
3. Verify all videos load correctly
4. Test the newsletter subscription form
5. Monitor site performance with Netlify Analytics

## Features Included

- **Latest News** - Cricket news updates
- **Live Scores** - Real-time match information
- **Top Players** - Player profiles and stats
- **Weather** - Match weather forecasts
- **Video Highlights** - Embedded YouTube videos
- **Search** - Search functionality
- **Newsletter** - Email subscription form
- **Responsive Design** - Mobile-friendly layout

## Support

For issues with Netlify deployment, visit [Netlify Documentation](https://docs.netlify.com)
