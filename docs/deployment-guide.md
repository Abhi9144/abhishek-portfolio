# GitHub Pages deployment guide

## 1. Create a GitHub repository

1. Sign in at https://github.com.
2. Click **New repository**.
3. Name it `abhishek-portfolio`.
4. Set it to **Public** if you want to use GitHub Free Pages.
5. Create the repository. Do not add another README if you are uploading this project folder as-is.

## 2. Upload the project

### Easiest method: GitHub website

1. Open your new repository.
2. Select **Add file → Upload files**.
3. Open the extracted `abhishek-portfolio` folder on your computer.
4. Drag the *contents* of that folder into the GitHub upload area. `index.html` must be at the repository root, not inside another nested folder.
5. Enter a commit message such as `Add personal portfolio`.
6. Click **Commit changes**.

### VS Code / Git method

Open the project folder in VS Code, open Terminal, and run:

```bash
git init
git add .
git commit -m "Add personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/abhishek-portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your actual GitHub username. If Git asks you to sign in, complete GitHub authentication in the browser.

## 3. Enable GitHub Pages

1. In the repository, open **Settings**.
2. Select **Pages** from the left menu.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`.
5. Click **Save**.
6. Wait for the deployment to finish. Your site URL will look like:

   `https://YOUR-USERNAME.github.io/abhishek-portfolio/`

## 4. Test the live website

Open the URL on both desktop and phone. Check the navigation, photography gallery, images, LinkedIn link and email link.

## 5. Update your site later

Edit `assets/js/data.js` or `assets/css/style.css`, save, then commit and push the changes. GitHub Pages will publish the new version automatically.

## Common problems

- **404 page:** confirm `index.html` is in the repository root and Pages is set to `main` + `/ (root)`.
- **CSS or images missing:** use relative paths such as `assets/css/style.css`, not paths beginning with `/` (the latter can break a project-site URL).
- **Changes not visible:** wait for the Pages deployment and hard-refresh the browser with `Ctrl + F5`.
- **Photos too large:** resize/compress them before committing. Avoid putting private images in a public repository.
