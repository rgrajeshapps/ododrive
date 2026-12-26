# OdoDrive — GitHub Pages site

Hosts the three public pages Apple requires for the App Store listing:
landing page, privacy policy and support page. Free, no server to maintain.

Files in this folder:

- `index.html` — landing page
- `privacy.html` — privacy policy (App Store Connect: Privacy Policy URL)
- `support.html` — support page (App Store Connect: Support URL)
- `README.md` — these steps (not shown on the site)

Support email on the pages: rgrajesh.apps@gmail.com

## Rajesh's steps (one action per step)

### 1. Create a GitHub account (skip if you already have one)

1. Go to https://github.com/signup
2. Sign up with rgrajesh.apps@gmail.com and pick a username.
   Remember the username — it becomes part of your URLs.

### 2. Create the repository

1. Go to https://github.com/new
2. Repository name: `ododrive`
3. Keep it **Public** (GitHub Pages needs a public repo on the free plan).
4. Do not tick "Add a README file" — we upload our own files.
5. Click **Create repository**.

### 3. Upload the files

1. On the new repository page, click **uploading an existing file**
   (or **Add file → Upload files**).
2. Unzip `github-pages.zip` on your Mac first.
3. Drag `index.html`, `privacy.html`, `support.html` and `README.md`
   into the upload box. Upload the files themselves, not the folder —
   they must sit at the top level of the repository.
4. Click **Commit changes**.

### 4. Turn on GitHub Pages

1. In the repository, click **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under "Build and deployment", Source: **Deploy from a branch**.
4. Branch: **main**, folder: **/ (root)**.
5. Click **Save**.
6. Wait 1–2 minutes, then refresh the Pages settings page.
   It shows "Your site is live at …" with your URL.

### 5. Your URLs

Replace `<username>` with your GitHub username:

- Landing: `https://<username>.github.io/ododrive/`
- Privacy: `https://<username>.github.io/ododrive/privacy.html`
- Support: `https://<username>.github.io/ododrive/support.html`

Open all three in your browser and check they load, and that the
Support / Privacy Policy links on the landing page work.

### 6. Give the URLs to Muse / App Store Connect

1. Send Muse the live privacy URL — the paywall link in the app
   (`example.com/ododrive/privacy` placeholder) must be replaced with it
   before the launch build is archived.
2. In App Store Connect → OdoDrive → App Information / version page:
   - Privacy Policy URL: `https://<username>.github.io/ododrive/privacy.html`
   - Support URL: `https://<username>.github.io/ododrive/support.html`
   - Marketing URL (optional): `https://<username>.github.io/ododrive/`

## Updating the pages later

Edit a file in the repository (pencil icon), commit, and GitHub Pages
republishes automatically within a minute or two. Keep the filenames
`privacy.html` and `support.html` unchanged so the App Store URLs
never break.
