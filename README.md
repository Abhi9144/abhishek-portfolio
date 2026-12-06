# Abhishek Yadav — Personal Portfolio

A static personal portfolio built with HTML, CSS and vanilla JavaScript, ready for GitHub Pages.

## Project structure

```text
abhishek-portfolio/
├── index.html                 # Website entry point
├── assets/
│   ├── css/
│   │   └── style.css          # All visual styling
│   ├── js/
│   │   └── app.js             # Website behaviour and rendering
│   ├── data/
│   │   └── portfolio.js       # Profile, links, projects and photo captions
│   └── images/
│       ├── profile/
│       │   └── profile.jpg    # Main profile picture
│       ├── gallery/           # Photography gallery and personal photos
│       ├── backgrounds/       # Background slideshow images
│       └── branding/          # Favicon and brand images
├── docs/
│   └── deployment-guide.md    # GitHub Pages instructions
├── .nojekyll
├── .gitignore
└── README.md
```

## Where to update things

- **Profile, bio, links, skills, projects, journey, photo captions:** edit `assets/data/portfolio.js`.
- **Main profile picture:** replace `assets/images/profile/profile.jpg`.
- **Gallery photos:** add images to `assets/images/gallery/`, then add their paths and captions in `assets/data/portfolio.js`.
- **Background slideshow:** add images to `assets/images/backgrounds/`, then add their paths in the `bgphotos` list in `assets/data/portfolio.js`.
- **Favicon/tab icon:** replace `assets/images/branding/favicon.jpeg` (keep the same filename and extension).
- **Design and colours:** edit `assets/css/style.css`.
- **Website interactions:** edit `assets/js/app.js`.

Keep image paths in `portfolio.js` in sync with the actual filenames. Do not delete an image while the data file still references it.

## Preview locally

Open `index.html` in a browser. For a more reliable preview, use the VS Code Live Server extension.

## Deploy with GitHub Pages

See [`docs/deployment-guide.md`](docs/deployment-guide.md). The Pages source should be set to branch `main` and folder `/(root)`.

## Security

This is a public static website. Never store passwords, private API keys, access tokens or private documents in this repository. A login check implemented only in browser JavaScript cannot securely protect private editing operations. Use a properly secured backend or trusted CMS if you later need a real admin dashboard.

## Live website

https://abhi9144.github.io/abhishek-portfolio/
