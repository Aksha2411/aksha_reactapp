# Deployment Guide

This guide will help you deploy your Fashion E-Commerce Store to get a live demo URL.

## Quick Deploy Options

### Option 1: Vercel (Easiest - Recommended)

1. **Via Vercel Website:**
   - Go to [vercel.com](https://vercel.com)
   - Sign up/Login with GitHub
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will auto-detect Vite settings
   - Click "Deploy"
   - Your site will be live in ~2 minutes!

2. **Via Vercel CLI:**
   ```bash
   npm i -g vercel
   vercel
   ```
   Follow the prompts and your site will be deployed.

**Your live URL will be:** `https://your-project-name.vercel.app`

---

### Option 2: Netlify

1. **Via Netlify Website:**
   - Go to [netlify.com](https://www.netlify.com)
   - Sign up/Login with GitHub
   - Click "Add new site" → "Import an existing project"
   - Connect your GitHub repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Click "Deploy site"
   - Your site will be live in ~2 minutes!

2. **Via Netlify CLI:**
   ```bash
   npm i -g netlify-cli
   npm run build
   netlify deploy --prod --dir=dist
   ```

**Your live URL will be:** `https://your-project-name.netlify.app`

---

### Option 3: GitHub Pages

1. Install gh-pages:
   ```bash
   npm install --save-dev gh-pages
   ```

2. Add to `package.json` scripts:
   ```json
   "deploy": "npm run build && gh-pages -d dist"
   ```

3. Update `vite.config.js`:
   ```js
   export default defineConfig({
     plugins: [react()],
     base: '/your-repo-name/', // Replace with your GitHub repo name
   })
   ```

4. Deploy:
   ```bash
   npm run deploy
   ```

5. Enable GitHub Pages:
   - Go to your repo → Settings → Pages
   - Source: `gh-pages` branch
   - Save

**Your live URL will be:** `https://your-username.github.io/your-repo-name`

---

## Testing Before Deployment

1. Build locally:
   ```bash
   npm run build
   ```

2. Preview the build:
   ```bash
   npm run preview
   ```

3. Check that everything works at `http://localhost:4173`

---

## Important Notes

- All platforms support automatic deployments when you push to GitHub
- Vercel and Netlify provide free SSL certificates
- All platforms offer free tier with generous limits
- Your cart data (localStorage) will persist per user's browser

---

## Need Help?

- **Vercel Docs:** https://vercel.com/docs
- **Netlify Docs:** https://docs.netlify.com
- **GitHub Pages Docs:** https://pages.github.com
