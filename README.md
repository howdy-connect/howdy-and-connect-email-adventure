# Howdy & Connect — V9

Static interactive campaign demonstration for a Texas A&M class project. No backend, registration service, or external dependencies are required. This is a prototype, not an official event registration site.

## Publish using GitHub Pages

1. Extract this ZIP. Create a GitHub repository (e.g. `howdy-connect`). For standard free GitHub Pages, use a public repository.
2. Commit the contents of the extracted folder to the root of the `main` branch. Keep `index.html`, `.nojekyll`, and `assets/` at the root. Do not upload the ZIP itself. Include the hidden `.nojekyll` file; if your upload interface omits it, create an empty file with that name in the repository.
3. In the repository, open Settings → Pages. Choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. When deployment succeeds, open the URL shown in Settings → Pages (typically `https://YOUR-USERNAME.github.io/howdy-connect/`).
5. Smoke-test both personas, all interest choices, registration and non-registration, attendance and no-show, and the email previews on desktop and mobile.

## Local test (optional)

From the extracted folder, run `python -m http.server 8000` (or `py -m http.server 8000` on Windows) and open `http://localhost:8000/`.

## Maintenance

All asset paths are relative, including dynamically selected email artwork. Preserve filename capitalization and folder structure. The site is served directly from `index.html`; no build step is needed. Upload only the website files, not interview transcripts, source research, or personal data. Keep a separate offline standalone HTML backup for the presentation.

The approved V9 website and image assets are unchanged. This package adds deployment documentation and `.nojekyll`.
