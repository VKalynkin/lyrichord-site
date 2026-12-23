# lyrichord-site

Website of the Versechord app, served by GitHub Pages.

- `index.html`: landing page.
- `privacy-policy.md`: the privacy policy source (same as `store/privacy-policy.md` in the app repo). Run `python3 build.py` (needs `pip install markdown`) to rebuild `privacy.html`.

## Domain versechord.com

The custom domain is switched on in Settings → Pages → Custom domain once DNS points to GitHub Pages; GitHub then adds a `CNAME` file. All links are relative, so the pages work on both addresses. The old address vkalynkin.github.io/lyrichord-site/ then redirects to versechord.com, and the privacy policy stays at `/privacy.html`. Keep `googleff1b58f379ae51aa.html` (Search Console verification).
