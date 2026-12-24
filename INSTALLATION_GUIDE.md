# Installation & Deployment Guide

This package contains two separate experiences:

- **GitHub profile README:** GitHub displays `README.md` on the profile when it is stored in a public repository whose name exactly matches the account username (`shaurya1233`).
- **Portfolio website:** GitHub Pages serves `index.html` as an independent website. Publishing the website does not replace the profile README.

The ZIP is a clean replacement build. It was not committed to the live GitHub repository by this process.

## 1. Extract the ZIP on Android

1. Download `SHAURYA1233_GOD_MODE_CYBERPUNK.zip`.
2. Open your Android Files app and locate the ZIP, commonly in **Downloads**.
3. Tap the archive and choose **Extract**. Keep the folder structure intact.
4. Open the extracted `SHAURYA1233_GOD_MODE_CYBERPUNK` folder.
5. Confirm that `README.md`, `index.html`, `style.css`, `script.js`, and `assets/` are present at the top level.

On a computer, use the built-in archive extractor or a trusted ZIP utility. Do not upload the ZIP as the only file in the GitHub repository; GitHub Pages needs the extracted files.

## 2. Back up the existing repository

1. Open the existing repository: <https://github.com/shaurya1233/shaurya1233>.
2. Download a copy of the current repository or save any unique text/assets that you want to retain.
3. Compare the existing content with this clean replacement build before overwriting it.
4. Do not delete an original file that contains work you still need. This package does not reproduce every historical source file byte-for-byte.

## 3. Upload the files to the existing repository

1. Sign in to GitHub as `shaurya1233` and open the existing `shaurya1233` repository.
2. Use **Add file → Upload files** where available.
3. Upload the extracted repository contents, keeping nested folders such as `assets/banners/`, `assets/icons/`, and `assets/terminal/` intact.
4. If the Android browser does not preserve nested folders, use a computer with GitHub Desktop or Git, or create the exact folder paths in GitHub's web editor before uploading the individual files.
5. Ensure `README.md`, `index.html`, `style.css`, `script.js`, and `assets/` are at the repository root—not inside an extra nested folder.
6. Commit the replacement to the repository's default branch, usually `main`.

For a Git-based workflow on desktop:

```bash
git clone https://github.com/shaurya1233/shaurya1233.git
# Copy the extracted package contents into the cloned repository.
git add -A
git commit -m "Rebuild profile and portfolio identity"
git push origin main
```

The commands above assume you have already authenticated with Git. Never put a password or access token into a source file or commit.

## 4. Replace the README safely

1. Open the current `README.md` and save a backup if you want to restore it later.
2. Replace its contents with this package's `README.md`.
3. Use GitHub's Markdown preview before committing.
4. Confirm that the local artwork links such as `./assets/banners/header.svg` resolve.

GitHub displays README Markdown. It does not execute the portfolio's custom CSS or JavaScript.

## 5. Enable GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages** under **Code and automation**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. Check the Pages settings and the repository **Actions** tab until the deployment reports success.
6. The expected website address is <https://shaurya1233.github.io/shaurya1233/>.

The expected URL is not proof of deployment. GitHub Pages must be enabled and the deployment must complete before the site is live.

## 6. Check the website

Open the expected Pages URL on Android and desktop after deployment. Check the header navigation, buttons, SVG artwork, project link, footer, and narrow-screen layout. The CSS includes responsive breakpoints and reduced-motion support, but a real device/browser review should still be performed after upload.

The website uses relative paths such as `./style.css`, `./script.js`, and `./assets/...` so that its resources work under the project subpath `/shaurya1233/`.

## 7. Customize identity and copy

- Edit the introduction and sections in `README.md` and `index.html`.
- Edit colors, spacing, typography fallbacks, and responsive rules in `style.css`.
- Edit menu behavior and progressive enhancements in `script.js`.
- Keep the display name and GitHub handle accurate.
- Only add technologies that genuinely reflect current learning or use.
- Do not add an email, phone number, or other personal contact route unless you explicitly want it public.

## 8. Replace or add artwork

- Artwork is in `assets/` and is original static SVG source.
- Preserve filenames when replacing an image, or update every reference in the README, HTML, CSS, and documentation.
- Keep SVG files valid XML with a `viewBox`, reasonable dimensions, and no external font or image dependency.
- The README uses static artwork. Do not assume SVG animations will run in every GitHub context.
- No raster PNG/WebP exports or GIF animations are included in this build.

## 9. Add a real project

1. Confirm the repository or live demo is public and accessible.
2. Add a project card in `index.html` with a truthful name, description, and working destination.
3. Add a matching concise entry in `README.md` if it belongs on the profile.
4. Only list technologies that are actually part of that project.
5. Do not invent stars, users, downloads, clients, or completion status.

## 10. Optional GitHub statistics

No external statistics, trophy, streak, activity-graph, or visitor-counter service is enabled by default. This avoids fragile embeds, third-party outages, rate limits, cached data, and unnecessary visitor tracking. If the owner later chooses a provider, review its current reliability, privacy practices, terms, and output before adding it. Do not add credentials to this repository.

## 11. License and funding status

`LICENSE` records that no standard open-source license has been selected. It is not a standard grant of reuse rights. Choose and add a recognized license only after making that decision. No `.github/FUNDING.yml` is included because no sponsorship account or funding destination was supplied.

## 12. Troubleshooting

- **Broken image:** confirm the path and filename case, especially the `assets/` subfolders.
- **404 for the site:** confirm Pages is enabled for `main` and `/(root)`, and check the Actions deployment result.
- **CSS or JS missing:** confirm `style.css` and `script.js` are beside `index.html` in the repository root.
- **Only README appears:** the profile README and Pages website are separate surfaces; check the Pages URL, not only the GitHub profile URL.
- **Old version appears:** refresh after deployment and check the Pages Actions run. Browser and CDN caching can temporarily show an older copy.
- **Folder paths are missing after phone upload:** upload the extracted folders with a workflow that preserves their directory structure, or create the exact nested paths in GitHub before uploading their contents.

For the official platform instructions, consult GitHub's documentation: <https://docs.github.com/pages>.
