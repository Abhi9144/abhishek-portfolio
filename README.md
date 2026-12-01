# Abhishek Yadav — Personal Portfolio

A static personal portfolio built with HTML, CSS and vanilla JavaScript. It is organized for GitHub Pages hosting.

## Project structure

```text
abhishek-portfolio/
├── index.html
├── assets/
│   ├── css/style.css
│   ├── js/data.js
│   ├── js/app.js
│   └── images/
│       ├── profile.jpg
│       ├── gallery/
│       └── backgrounds/
├── docs/deployment-guide.md
├── .nojekyll
├── .gitignore
└── README.md
```
## My Portfolio
https://abhi9144.github.io/abhishek-portfolio/?utm_source=chatgpt.com
## Edit your portfolio

1. Open `assets/js/data.js`.
2. Update your name, college, branch, bio, links, skills, projects and journey.
3. Save the file and refresh the website.

All photos live as normal image files: gallery photos in `assets/images/gallery/`, slideshow backgrounds in `assets/images/backgrounds/` and the profile picture at `assets/images/profile.jpg`. `data.js` only stores their paths (for example `assets/images/gallery/full-moon.jpg`), so do not delete an image that `data.js` still points to.

## Preview locally

Open `index.html` in a browser. For a more reliable local preview, use the VS Code **Live Server** extension and choose **Open with Live Server**.

## Deploy with GitHub Pages

See [`docs/deployment-guide.md`](docs/deployment-guide.md).

## Important security note

This GitHub Pages version is a static public website. Do not put passwords, private API keys, access tokens, or personal documents in this repository. The original uploaded file contained a browser-side Admin Studio and Firebase-related code. The public Admin entry point and automatic cloud polling have been disabled in this organized static version. A login check implemented only in browser JavaScript is not secure for protecting private editing operations. If you later want a real admin dashboard, use a properly secured backend or a trusted CMS with server-side authentication and database rules.
