# Portfolio site

Plain HTML/CSS. There's no build step and nothing to install. It runs free on GitHub Pages.

## Put it online (about 5 minutes)
1. On GitHub, create a **public** repo named exactly `YOUR-USERNAME.github.io`.
2. Upload everything in this folder to the repo: drag and drop it on the repo page, or use `git push`.
3. Go to the repo's **Settings → Pages**, set Source to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io`.

## Make it yours
- **Links:** search every file for `TODO` (your email, GitHub, LinkedIn and YouTube). If you don't have a YouTube channel, delete its icon block.
- **Photos:** put JPGs in `images/` using these exact names. Each one replaces its gray placeholder automatically.
  - `me.jpg` (portrait for the home page)
  - `robotic-arm.jpg`, `christmas-light-show.jpg`, `rfid-attendance.jpg`, `riscv-datapath.jpg`, `particle-simulator.jpg`, `voice-assistant.jpg`
  - Square-ish photos of the real build on a clean background look best.
- **Resume:** put `resume.pdf` in the root folder.
- **Write-ups:** each project page is `projects/<name>.html`. The yellow highlighted spots are placeholders for details only you know. Replace them, or delete them.

## Add a new project
1. Copy any file in `projects/`, rename it, and edit its title and text.
2. Add a card for it in `projects.html`: copy one `<a class="card">…</a>` block and change the link, image and title.
3. Add `images/<name>.jpg`.

## Custom domain (optional)
With the GitHub Student Developer Pack you can get a free domain for a year from Name.com or Namecheap. Set the domain under **Settings → Pages → Custom domain**, then follow GitHub's DNS instructions.
