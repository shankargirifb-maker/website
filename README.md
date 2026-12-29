# Phoenix Digital Hub — GitHub Pages edition

A static, responsive course and personal-brand website plus Admin Studio. The public pages and content editor work without Node, PHP, a database or a paid hosting service. Published content is stored in `content.json`. Your own GitHub account controls repository changes.

## 1. Deploy to GitHub Pages

1. Extract the ZIP.
2. Create a **public** GitHub repository (for example, `phoenix-digital-hub`). If you have a suitable plan for private repository Pages, that can work too; public site content remains publicly visible.
3. Upload the extracted files and folders **themselves** to the root of the repository. Include `index.html`, `admin.html`, `app.js`, `admin.js`, `styles.css`, `admin.css`, `content.json`, `assets/`, and `.nojekyll`.
4. Commit them to the `main` branch. In GitHub, go to Settings → Pages → Build and deployment. Select **Deploy from a branch**, **main**, and **/ (root)**; save.
5. Wait for GitHub to provide and verify the Pages URL. Example: `https://YOUR-USERNAME.github.io/phoenix-digital-hub/`.
6. Your admin URL is the same base URL with `admin.html` appended.

To use an existing custom domain, configure it in the repository's Pages settings and add the DNS records GitHub instructs you to create. Do not modify the current domain's DNS without authorization. Enable HTTPS when available.

## 2. Admin Studio

- Home, Courses, YouTube Mastery, About, Community, Brand & identity, and Links & contact are editable.
- Add or remove courses, course highlights, curriculum groups, FAQ entries, audience cards, testimonials, and benefits. Update images via an existing asset path, HTTPS image link, or JPEG / PNG / WebP upload. Uploads are resized and kept in the content JSON.
- **Save draft** stores changes in the current browser. **Preview draft** opens a preview of those changes; visitors do not see them until publishing.
- **Export content JSON** downloads a backup. Import a backup to restore or upload it manually via GitHub.
- The slug `youtube-mastery` is reserved for the detailed mastery page and must remain present.

## 3. Publish content from Admin Studio

1. On your own trusted GitHub Pages site, open `admin.html`.
2. Create a fine-grained PAT at https://github.com/settings/personal-access-tokens/new. Select only the intended repository, set a short expiration, grant **Contents: Read and write** (Metadata read is automatic), and complete any organization approvals. Do not make the token public, paste it into this chat, or save it in a repository.
3. Open **GitHub publishing**. Enter owner, repository and branch exactly as used for Pages. Enter the PAT locally in the password field. Click Connect GitHub.
4. The portal checks repository access, reads the live revision and loads that content. If you have an existing local draft, you can preserve it instead.
5. Edit the content, preview, and select **Publish to GitHub**. Confirm the destination. The portal checks the file's SHA for concurrent edits, then creates a commit using the GitHub REST API.
6. Check the repository's Pages/Actions deployment status. On successful Pages rebuild, refresh the site. If branch rules prohibit direct commits, use Export content JSON and replace the file using your repository's normal approved PR process.
7. Disconnect when done and revoke the token when no longer needed.

The editor interface is publicly accessible because Pages is static. The portal does **not** embed a fake password or expose a privileged server. Real write access is enforced by GitHub; the PAT exists only in the current tab's memory, is cleared from the form, and is not persisted. Locally saved drafts are not secrets and must never contain personal data or credentials. Use this portal only on a site you own and trust. No visitor accounts, payment processing or database are included.

## 4. What to check before going live

- Replace the recording-derived photos and course covers with original full-resolution assets, if available.
- Confirm the listed Rs 1,499 offer, original price, lifetime access and refund policy before making them public.
- In Links & contact, replace the existing-page fallback webinar and community URLs with your actual registration/invite links. Add official WhatsApp, Facebook and YouTube URLs.
- In Courses, replace each booking URL with its actual enrollment/payment destination. The original website URLs currently act as fallbacks; the package does not process payments.
- Review all content, especially the testimonials and course descriptions, for accuracy and permission to publish.

## 5. Local preview

A browser can't reliably fetch JSON when the HTML is opened directly via file://. Use a local server:

```bash
# Run inside the folder containing index.html
python -m http.server 8080
```

Open http://localhost:8080/ for the website and http://localhost:8080/admin.html for the editor. A GitHub connection is not needed for local drafts, export or preview.

## Files

- `index.html`: page shell and hash-based navigation designed to work on GitHub Pages
- `app.js`, `styles.css`: accessible responsive public website
- `admin.html`, `admin.js`, `admin.css`: Admin Studio and GitHub API publishing
- `content.json`: editable site data
- `assets/`: photos and covers cropped from the supplied recording
- `.nojekyll`: disables Jekyll transformations
