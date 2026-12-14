DCPL 2.0 — Netlify deployment package

This package has the website files placed at the ZIP root.
The homepage is index.html.

Netlify (manual deploy):
1. Extract this ZIP on your Android phone.
2. In Netlify, use Add new site / Deploy manually (or Netlify Drop).
3. Upload the extracted DCPL2.0_Netlify_Ready folder, or its contents as supported by the upload screen.
4. For GitHub deployment, upload the contents of this folder to the repository root, then import that repository into Netlify.

For a plain HTML/CSS/JavaScript site:
- Build command: leave blank
- Publish directory: . (repository root)

Note: This is a static hosting package. Any feature that requires a server, database, or secure API must have that backend configured separately. Review browser console/network errors after deployment.
