# DataGenius AI website

A responsive, static product website for the DataGenius AI desktop application.

## Files
- `index.html` — page content and layout
- `styles.css` — responsive light-theme styling
- `script.js` — mobile navigation and current year

## Preview locally
1. Extract the ZIP.
2. Open the `DataGeniusAI_Website` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

No build step or package installation is required.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `datageniusai-website`.
2. Upload `index.html`, `styles.css`, `script.js`, and this README to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. GitHub Pages will provide a public URL after deployment.

## Connect a custom domain
1. First register `datageniusai.com` through a domain registrar. Availability and pricing must be checked there.
2. In GitHub repository **Settings → Pages → Custom domain**, enter `www.datageniusai.com` and save.
3. At your registrar, add the DNS record GitHub Pages currently specifies for `www` (normally a CNAME pointing to `<your-github-username>.github.io`). Follow GitHub's current documentation because DNS requirements can change.
4. Enable **Enforce HTTPS** after DNS verification is complete.

## Before public launch
- The domain in the request is a preferred name, not a verified registration.
- The three download cards intentionally say "Coming soon". Do not add links until installers exist and have been tested on each target OS.
- Add a real support email and privacy policy before collecting user information.
- Replace product claims and screenshots with verified current product capabilities.
- Build and test Windows, macOS and Linux packages separately. Consider code signing/notarization and malware scanning.
- The website is static and does not upload, process, or store visitors' datasets.

## Deploy with Vercel (alternative)
1. Push the website files to GitHub.
2. Sign in to Vercel and import the repository.
3. Choose the framework preset **Other**; leave build command and output directory empty/default for a static site.
4. Deploy, then add the custom domain in Vercel project settings and follow its DNS instructions.
