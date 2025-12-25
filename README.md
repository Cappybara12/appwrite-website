# Why Appwrite - One Page Website

A simple, minimalist one-page website showcasing why Appwrite.

## Files Structure

- `index.html` - Main HTML file
- `styles.css` - CSS styling
- `true.svg` - Appwrite logo

## Deployment to Appwrite Sites

Follow these steps to deploy your website to Appwrite Sites:

### Step 1: Initialize Git Repository

If you haven't already, initialize a git repository in this folder:

```bash
git init
git add .
git commit -m "Initial commit: Why Appwrite one-page website"
```

### Step 2: Create GitHub Repository

1. Go to GitHub and create a new repository (e.g., `why-appwrite-site`)
2. **Do not** initialize it with README, .gitignore, or license (since you already have files)
3. Copy the repository URL

### Step 3: Connect to GitHub

```bash
git remote add origin <your-github-repo-url>
git branch -M main
git push -u origin main
```

### Step 4: Connect Repository to Appwrite Sites

1. Log into your Appwrite Console
2. Navigate to **Functions & Sites** section
3. Click on **Sites** in the left sidebar
4. Click **Create Site** button
5. Fill in the details:
   - **Name**: Give your site a name (e.g., "why-appwrite")
   - **Repository**: Connect your GitHub repository
   - Select the repository you just pushed
   - **Branch**: Select `main` (or your default branch)
   - **Root Directory**: Leave as `/` (since files are in root)
   - **Build Command**: Leave empty (static site, no build needed)
   - **Output Directory**: Leave as `/` (or leave empty)
6. Click **Create**

### Step 5: Deploy

Once the site is created, Appwrite Sites will automatically:
- Clone your repository
- Deploy the static files
- Provide you with a deployment URL

Your site should be live at the provided URL!

## Notes

- This is a static site, so no build process is needed
- All files (HTML, CSS, SVG) are in the root directory
- The site is responsive and works on mobile devices
- The design follows a minimalist black and white aesthetic with monospace font

