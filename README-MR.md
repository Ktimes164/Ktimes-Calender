# Ktimes Calendar 2027 — GitHub Pages

## Repository structure
- `index.html` — landing page with links to both calendars
- `ktimes/index.html` — KTimes Media calendar
- `devansh/index.html` — Devansh calendar

## Publish with GitHub Pages
1. Upload the contents of this folder to the **root** of your GitHub repository (not the enclosing folder).
2. Commit the files to the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. If GitHub says Pages requires a public repository, either make the repository public after checking it contains no secrets, or use Cloudflare Pages with the private repository.

## Expected URLs
- Main page: `https://ktimes164.github.io/Ktimes-Calender/`
- KTimes: `https://ktimes164.github.io/Ktimes-Calender/ktimes/`
- Devansh: `https://ktimes164.github.io/Ktimes-Calender/devansh/`

These URLs become live only after GitHub Pages successfully deploys.

## Important
The calendar pages are static HTML files. Keep each calendar's HTML in its own `index.html`. Do not paste HTML into `.github/workflows/*.yml`; YAML workflow files must contain YAML only.
