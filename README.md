# Pickaxia website

This folder is the Pickaxia download site. GitHub hosts it for free:
**GitHub Pages** serves the page, and a **GitHub Release** holds the big
game files that its Download buttons point to.

What's in here:

- `index.html`: the download page. The pictures are built into it.
- `play.html`: the browser version of the game, for phones, tablets and Macs.

## 1. Make the repository

1. Sign in at github.com, then click **New** (or the **+** menu, then **New repository**).
2. Name it `pickaxia`, make it **Public**, and click **Create repository**.

## 2. Upload the website

1. On the new repository's page, click **uploading an existing file** (or **Add file**, then **Upload files**).
2. Drag in `index.html`, `play.html` and `README.md`.
3. Click **Commit changes**.

## 3. Turn on GitHub Pages

1. In the repository, open **Settings**, then **Pages** in the left sidebar.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Pick the branch **main** and the folder **/ (root)**, then click **Save**.
4. After a minute or two the page says your site is live at
   `https://YOUR-NAME.github.io/pickaxia/`.

## 4. Add the game files as a release

The game files are too big to go in the repository itself, so they go in a release.

1. On the repository's main page, find **Releases** on the right and click
   **Create a new release**.
2. Click **Choose a tag**, type `v1.0.0`, and choose **Create new tag**.
3. Title it `Pickaxia 1.0.0`.
4. Drag `Pickaxia-Windows.zip` into the box that says **Attach binaries**.
   Wait until it finishes uploading.
5. Click **Publish release**.

That's it. Each Download button fetches its file from your newest release.
The big button picks Windows or Linux to match the visitor's computer, and
sends phone and Mac visitors to the browser version.

**Keep the file names exactly as they are**, because the buttons look for those names.

## Later

- **The Linux app:** add `Pickaxia-Linux.zip` to the release, then change `linux: false`
  to `linux: true` near the bottom of `index.html`.

- **A new version:** make a new release (for example `v1.1.0`) with files of the
  same names. The buttons switch to it by themselves. Also change
  `version: '1.0.0'` near the bottom of `index.html`.
- **The Mac app:** add `Pickaxia-Mac.zip` to the release, then change `mac: false`
  to `mac: true` near the bottom of `index.html`.
- **Hosting somewhere other than GitHub Pages:** set `repo: 'YOUR-NAME/pickaxia'`
  near the bottom of `index.html`, so the buttons know where the release is.
