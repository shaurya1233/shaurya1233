# Installation & Deployment Guide

This repository has two separate surfaces:

- **GitHub profile README:** GitHub displays `README.md` on your profile when it is stored in a public repository whose name exactly matches your username (`shaurya1233`).
- **Portfolio website:** GitHub Pages hosts `index.html` as a separate website. Publishing the website does not replace the profile README.

## 1. Extract the ZIP on Android
1. Download `SHAURYA1233_GOD_MODE_CYBERPUNK.zip`.
2. Open your Files app and locate the ZIP, usually in **Downloads**.
3. Tap it and choose **Extract**. If your file manager cannot extract ZIP files, use a trusted archive utility.
4. Open the extracted `shaurya1233` folder and confirm that `README.md`, `index.html`, `style.css`, `script.js`, `assets`, and `.github` are present.

## 2. Upload the repository to GitHub
1. Sign in to [github.com](https://github.com) as `shaurya1233`.
2. Open the repository named `shaurya1233`. If it does not exist, create a repository with that exact name.
3. For the profile README to appear, the repository must be **public** and named exactly the same as the account username.
4. On GitHub mobile web, open the repository and use **Add file → Upload files** if available. Select the extracted files. For large folder uploads, GitHub Desktop or Git's command line on a computer is more reliable.
5. Commit the uploaded files to the default branch (usually `main`).

**Important:** The web upload interface may not preserve a whole folder tree conveniently on every phone/browser. If folder upload is unavailable, use GitHub's web editor to create folders by including paths in filenames, or use GitHub Desktop/Git on a computer. Do not upload only the README if you want the website and artwork too.

## 3. Replace the existing README safely
1. Open the existing `README.md` in the `shaurya1233` repository.
2. Copy its contents to a private backup note if you may need to restore it.
3. Upload this package's `README.md` and choose to replace the existing file.
4. Preview the rendered Markdown before committing. GitHub does not execute custom JavaScript or CSS inside a README.

## 4. Enable GitHub Pages
1. Open repository **Settings**.
2. Choose **Pages** under **Code and automation**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. Wait for GitHub Pages to publish. The expected address is `https://shaurya1233.github.io/shaurya1233/`.
6. If the page does not appear, check the Pages status and Actions tab. Publishing can take several minutes.

## 5. Publish and verify the portfolio
- Open the Pages URL on Android and desktop.
- Check navigation, links, typography, and images at a narrow phone width.
- The website uses relative paths, so keep `index.html`, `style.css`, `script.js`, and the `assets/` folder together in the repository root.
- The profile README is displayed on `github.com/shaurya1233`; the website is displayed at the GitHub Pages URL. They are independent.

## 6. Customize banners and artwork
- Edit SVG files in `assets/` with a text editor or SVG-capable editor.
- Keep SVG text concise and use a `viewBox` so artwork scales.
- `assets/header.svg`, `assets/welcome.svg`, and `assets/footer.svg` are used by the README.
- `assets/terminal/terminal-dashboard.svg` is the README terminal preview.
- If you replace an SVG, preserve its filename or update every reference to it.

## 7. Edit personal information
- Update the introduction, focus areas, and featured project table in `README.md`.
- Update the title, meta description, about copy, and project cards in `index.html`.
- Replace starter project entries only with real work. Add real repository links and accurate descriptions.
- The current public contact method is GitHub. Add an email or other contact only if you explicitly want it public.

## 8. Optional external statistics
The README embeds:
- `github-readme-stats.vercel.app` — overview and top languages.
- `streak-stats.demolab.com` — contribution streak.
- `github-readme-activity-graph.vercel.app` — activity graph.
- `github-profile-trophy.vercel.app` — trophies.
These services are external, may be rate-limited or unavailable, and can change their output. Review their terms/privacy practices before relying on them. They are not hosted by GitHub Pages. No personal API key is included. A visitor counter is omitted by default to avoid unnecessary tracking.

## 9. Update projects
1. Add a project row in `README.md`.
2. Add or update a project card in `index.html`.
3. Link only to a real public repository or live demo.
4. Use a truthful status label such as `ACTIVE`, `IN PROGRESS`, or `ARCHIVED`.

## 10. Maintain the repository
- Keep `CHANGELOG.md` current when making meaningful releases.
- Follow `CONTRIBUTING.md` for proposed changes.
- Never commit `.env` files, passwords, API keys, private tokens, or service-account credentials.
- Review GitHub Pages deployment after changing file paths.
- Recheck mobile layout and reduced-motion behavior after visual changes.

## Optional local preview
If you have a computer with Python installed, run this from the repository directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. No build step or package installation is required.
