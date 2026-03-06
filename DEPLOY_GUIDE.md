# REGICIDE Chess — Netlify Deployment Guide

---

## Step 1: Set Up Your GitHub Repository

### 1.1 — Create a GitHub Account
If you don't have one, go to https://github.com and sign up for free.

### 1.2 — Create a New Repository
1. Click the **"+"** icon (top right) → **"New repository"**
2. Name it: `regicide-chess`
3. Set visibility to **Public** (required for free Netlify)
4. Click **"Create repository"**

### 1.3 — Upload Your Files
You only need **one file**: `index.html`

**Option A — GitHub Web Interface (easiest):**
1. On your new repo page, click **"uploading an existing file"**
2. Drag and drop `index.html` into the upload area
3. Scroll down, write a commit message like `"Initial commit"`
4. Click **"Commit changes"**

**Option B — Git Command Line:**
```bash
git init
git add index.html
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/regicide-chess.git
git push -u origin main
```

---

## Step 2: Deploy to Netlify

### 2.1 — Create a Netlify Account
1. Go to https://netlify.com
2. Click **"Sign up"** → choose **"Sign up with GitHub"** (recommended — links your account automatically)
3. Authorize Netlify to access your GitHub

### 2.2 — Import Your GitHub Repository
1. On the Netlify dashboard, click **"Add new site"** → **"Import an existing project"**
2. Click **"Deploy with GitHub"**
3. Find and select your **`regicide-chess`** repository
4. Click it to continue

### 2.3 — Configure Build Settings
For a plain HTML project, no build tools are needed:

| Setting | Value |
|---|---|
| Branch to deploy | `main` |
| Build command | *(leave empty)* |
| Publish directory | `.` *(or leave empty)* |

Click **"Deploy site"**

### 2.4 — Wait for Deployment
Netlify will deploy your site in about 30–60 seconds.
You'll see: `Site is live` with a URL like:
```
https://random-name-12345.netlify.app
```

---

## Step 3: Set a Custom Domain Name (Optional)

### 3.1 — Use a Free Netlify Subdomain
1. Go to **Site settings** → **Domain management**
2. Click **"Options"** → **"Edit site name"**
3. Change it to something like: `regicide-chess.netlify.app`

### 3.2 — Use Your Own Domain
If you own a domain (e.g. from Namecheap or GoDaddy):
1. Go to **Site settings** → **Domain management** → **"Add custom domain"**
2. Enter your domain name
3. Follow the DNS instructions Netlify provides
4. Netlify auto-generates a free SSL certificate

---

## Step 4: Enable Automatic Deployments

Once connected, every time you push a change to GitHub, Netlify **automatically redeploys** your site.

To update your chess game:
1. Edit `index.html` on your computer
2. Run:
```bash
git add index.html
git commit -m "Update chess game"
git push
```
3. Netlify detects the push and redeploys in ~30 seconds.

---

## Step 5: Share Your Game

Your live URL will be something like:
```
https://regicide-chess.netlify.app
```

Share it anywhere — it works on desktop and mobile browsers, no installation needed.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Blank page | Make sure `index.html` is in the root of the repo, not inside a folder |
| Old version showing | Clear your browser cache (Ctrl+Shift+R) or wait a few minutes |
| Build failed | Check Netlify's deploy log; for plain HTML there should be no errors |
| Custom domain not working | DNS propagation can take up to 48 hours |

---

## Project File Structure

```
regicide-chess/
└── index.html        ← The entire game (self-contained)
└── DEPLOY_GUIDE.md   ← This file (optional, can delete)
```

The entire chess application is contained in a **single HTML file**. No npm, no build step, no dependencies to install.

---

*Regicide Chess — The Royal Game*
