# Capstone Showcase — Static Site

This is a minimal static site you can host on GitHub Pages to showcase your capstone project. It includes:

- A poster image (first section)
- One or more demo videos (HTML5 <video> tags)
- A team photo gallery

Files in this folder:
- `index.html` — single-page site
- `styles.css` — simple responsive styles
- `assets/` — place your `images/` and `videos/` here

How to use
1. Replace the placeholder files in `assets/images/` and `assets/videos/`:
   - `assets/images/poster.jpg` — your poster image (JPG/PNG)
   - `assets/videos/demo1.mp4`, `assets/videos/demo2.mp4` — demo videos (MP4 recommended)
   - `assets/images/team.jpg` — one group/team photo (will be shown prominently)
   - `assets/images/process1.jpg`, `assets/images/process2.jpg`, ... — process or progress photos documenting your work

2. Preview locally: open `index.html` in your browser.

Publish on GitHub Pages (user site)
- If you want a personal `username.github.io` site, create a repo named exactly `username.github.io` and push these files to the `main` branch. Example (PowerShell):

```powershell
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```

- GitHub Pages will publish the `main` branch root for a `username.github.io` repo automatically (may take a minute).

Publish as a project page
- For a repo named differently, enable Pages from the repository settings and publish from the `gh-pages` branch or from the `main` branch `/ (root)` or `/docs` folder per GitHub settings. Using a `gh-pages` branch is common if you want the site separate from source files.

Tips
- Consider hosting large demo videos on YouTube or Vimeo and embedding them if you exceed GitHub Pages file-size or bandwidth limits.
- Optimize images (resize to web-friendly resolutions) to keep the repo small.

If you want, I can also:
- Add sample placeholder images so the site visually loads right away.
- Convert this into a small generator that accepts your images and outputs the site.
