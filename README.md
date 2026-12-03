# Dapur Jimat Uploader legal pages

- `index.html` — landing page with links to both legal pages
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service

The pages are self-contained static HTML with no build step. To preview them locally, run `python3 -m http.server 8000 --bind 127.0.0.1` from this directory and open <http://127.0.0.1:8000/>.

Publish all three HTML files in the same directory on a public HTTPS static host. In the TikTok developer form, use the public URLs for `privacy.html` and `terms.html`. Check that both pages open without signing in before submitting them.
