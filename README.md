# METEORS Band Website

Static website for METEORS, a modern rock, funk, pop, and groove-based band. The site uses the supplied METEORS artwork as its visual foundation and is published with GitHub Pages:

**Live site:** https://odbjegli.github.io/meteors-band-website/

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- No build tools, frameworks, npm packages, remote fonts, or external UI libraries

## Folder Structure

```text
meteors-band-website/
├── AGENTS.md
├── README.md
├── .gitignore
├── .nojekyll        (tells GitHub Pages to serve the files as they are)
├── index.html
├── assets/
│   ├── README.md
│   ├── audio/
│   ├── icons/
│   ├── images/
│   │   ├── meteors-background.png
│   │   ├── meteors-banner.png
│   │   ├── meteors-poster-landscape.png
│   │   └── meteors-poster-square.png
│   └── video/
├── css/
│   └── styles.css
└── js/
    └── main.js
```

## Preview on Windows

From the project folder, run:

```powershell
Start-Process .\index.html
```

The website works directly from the local file system.

## Editing Guide

To edit the band biography, open `index.html` and search for:

```html
<!-- EDIT: Replace with official METEORS biography -->
```

To change the tagline, update the hero text in `index.html`:

```html
Groove in motion.
Rock energy. Funk rhythm. Pop instinct.
```

To change colors, edit the CSS variables near the top of `css/styles.css`.

To replace images, add new files to `assets/images/`, preserve useful aspect ratios, update image paths in `index.html`, and keep meaningful `alt` text. Do not overwrite the supplied artwork unless that is an intentional approved change.

To add band members, duplicate or remove `.member-card` blocks in the Band section of `index.html`. Replace the placeholder name, role, biography, social link, and optional avatar/photo.

To add music files, place MP3 files in `assets/audio/`, then replace the placeholder buttons in the Music section with real audio links or accessible audio controls. Avoid adding broken `<audio>` elements before sources exist.

To add YouTube links, replace the `https://example.com/...` placeholder links in the Media and Contact sections with official URLs. Do not embed videos until official URLs are supplied.

To add concert dates, use the commented event pattern in the Live section of `index.html`. Only add confirmed dates, venues, cities, and ticket links.

To update booking details, search for `booking@example.com` in `index.html` and replace it with the official booking email.

## Publishing (GitHub Pages)

The repository `odbjegli/meteors-band-website` is public, and GitHub Pages
publishes the `main` branch from the root folder. There is no build step:
whatever is on `main` is the live site.

Working copy on Windows: `C:\Projects\meteors-band-website`.

To publish a change:

```powershell
git status                      # see what changed
Start-Process .\index.html      # check it locally first
git add .
git commit -m "Describe the change"
git push                        # the live site updates within a minute or two
```

To undo a published change, revert its commit and push again:

```powershell
git log --oneline -5
git revert <commit>
git push
```

Commits use the author name `odbjegli` with the GitHub noreply email.

## Still to fill in

- Social links (`https://example.com/...`) in the Media and Contact sections
- `booking@example.com`
- Band member cards (names, roles, photos)
- Music buttons (no audio files yet)

Newer artwork is kept outside the repo; add pictures to `assets/images/` only
when they are used on the site.

## Optional Image Optimization

For production, consider creating WebP copies of large artwork and using `<picture>` elements with PNG fallbacks. Keep the original PNG files intact and do not replace them without approval.
