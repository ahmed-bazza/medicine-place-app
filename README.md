# Dr Bazza Clinic Handouts

Static GitHub Pages package for the Medicine Place and OYA Hermitage Clinic handouts.

## Files

- `index.html` — landing page
- `medicine-place.html` — Medicine Place handout
- `oya-hermitage.html` — OYA Hermitage Clinic handout
- `.nojekyll` — disables Jekyll processing on GitHub Pages

## Deploy to GitHub Pages

### Option 1: GitHub web upload

1. Create a new GitHub repository, for example: `drbazza-handouts`.
2. Upload all files from this folder into the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **root**
5. Save.
6. The site will usually be available at:
   `https://YOUR-GITHUB-USERNAME.github.io/drbazza-handouts/`

### Option 2: Command line

```bash
git init
git add .
git commit -m "Add clinic handout pages"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/drbazza-handouts.git
git push -u origin main
```

Then enable GitHub Pages from **Settings → Pages**.

## Optional custom domain

To use a custom subdomain such as `handouts.drbazza.ca`, add a file named `CNAME` containing:

```text
handouts.drbazza.ca
```

Then add the appropriate DNS record in your domain provider.
