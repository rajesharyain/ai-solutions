# AI Solutions — Static Website (GitHub Pages)

This repository contains a ready-to-deploy static website built for a fictional AI venture in collaboration with Bootcoding.

## What's included
- `index.html`, `about.html`, `usecases.html`, `usecase-retail.html`, `usecase-ecommerce.html`, `casestudies.html`, `services.html`, `contact.html`
- `style.css` — shared stylesheet
- `LICENSE` — MIT

## Quick steps to deploy on GitHub Pages

### Option A — Use GitHub web UI (fastest, no terminal)
1. Create a new repository on GitHub (for example, `ai-solutions-bootcoding`) and **do not** initialize with a README.
2. Click **Add file → Upload files** and upload all files from this bundle.
3. Commit the changes to the `main` branch.
4. Go to the repository **Settings → Pages** (or **Settings → Pages & deployments**) and set the source to:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save. Your site will be published at `https://<your-username>.github.io/<repo-name>/`

### Option B — Use Git locally
```bash
# create repo locally (or clone an empty remote)
git init
git add .
git commit -m "Initial site"
# on GitHub create a repo named ai-solutions-bootcoding (or any name)
git remote add origin https://github.com/<your-username>/ai-solutions-bootcoding.git
git branch -M main
git push -u origin main
```
Then enable GitHub Pages in Settings → Pages, choose `main` branch and root folder.

### Optional: Use the GitHub CLI
```bash
# from the project directory
gh repo create ai-solutions-bootcoding --public --source=. --push
```
Then visit your repo settings to enable Pages (if it wasn't enabled automatically).

## Custom domain
1. Add a `CNAME` file to the repo root containing your domain (e.g., `www.example.com`).
2. Set an A record and/or CNAME in your DNS provider per GitHub Pages instructions.
3. Configure HTTPS in the Pages settings.

## Notes for customization
- Update contact details in `contact.html`.
- Replace placeholder texts with your real bios, logos, and portfolio links.
- For a working contact form, integrate with Formspree, Netlify Forms or similar.

---

If you'd like, I can:
- Add a GitHub Actions workflow to automatically build & publish to `gh-pages`.
- Wire the contact form to Formspree (static) so messages forward to your email.
- Convert the design to a Tailwind-based template.
