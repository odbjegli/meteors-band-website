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

## Preview

The website works directly from the local file system: open `index.html` in a
browser (on Windows: `Start-Process .\index.html` from the project folder).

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

Band members (currently Aneta on drums, Bruno on bass, Martin on guitar) are `.member-card` blocks in the Band section of `index.html`; duplicate or remove a block to change the line-up, and update each card's name, role, bio, social link and optional photo.

To add music files, place MP3 files in `assets/audio/`, then replace the placeholder buttons in the Music section with real audio links or accessible audio controls. Avoid adding broken `<audio>` elements before sources exist.

To add YouTube links, replace the `https://example.com/...` placeholder links in the Live & Booking section with official URLs. Do not embed videos until official URLs are supplied.

To add concert dates, use the commented event pattern in the Live & Booking section of `index.html`. Only add confirmed dates, venues, cities, and ticket links.

To update booking details, search for `booking@example.com` in `index.html` (it appears 3 times) and replace it with the official booking email.

## Publishing (GitHub Pages)

The repository `odbjegli/meteors-band-website` is public, and GitHub Pages
publishes the `main` branch from the root folder. There is no build step:
whatever is on `main` is the live site.

Changes are made with Claude: it edits this repository, shows a preview, and
commits and pushes (author `odbjegli`) only after approval. There is no
permanent local working copy; GitHub is the source of truth.

To work on a local copy instead:

```powershell
git clone https://github.com/odbjegli/meteors-band-website.git
cd meteors-band-website
```

To publish a change from a local copy (run `git pull` first):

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

- Social links (`https://example.com/...`): the Live & Booking section, "Follow the Signal" and each band member's "Connect with the crew" link
- Music: the three Play buttons show "Audio sample coming soon." until audio files are added
- Booking email: `booking@example.com` is a placeholder (example.com is reserved for examples, so mail can never reach anyone); replace it with the band's real address

Newer artwork is kept outside the repo; add pictures to `assets/images/` only
when they are used on the site.

## Optional Image Optimization

For production, consider creating WebP copies of large artwork and using `<picture>` elements with PNG fallbacks. Keep the original PNG files intact and do not replace them without approval.
