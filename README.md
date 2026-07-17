This is for the future website developer, in case we want to do the institution model and adopt thjis to their style, etc. 


# Vic Research Hub — Job Board

Single-page site listing VRH/VAIH two-week trainee postings.

## Publish on GitHub Pages

1. Go to github.com → **New repository** → name it `vic-research-hub` → Public → Create.
2. On the empty repo page, click **uploading an existing file**, drag in `index.html` (and this README), and **Commit changes**.
3. Repo **Settings → Pages** → under "Branch" choose `main` and `/ (root)` → **Save**.
4. After ~1 minute your site is live at `https://YOUR-USERNAME.github.io/vic-research-hub/`.

## Editing

- **Application link:** in `index.html`, replace `APPLY_FORM_URL` (near the top of the `<script>` section) with your real Google Form link.
- **Add/remove jobs:** edit the `JOBS` array in `index.html` — each posting is one `{ ... }` block. Copy a block to add a job.
- After editing, upload the updated `index.html` to the repo again (GitHub → the file → pencil icon also works for editing in the browser).
