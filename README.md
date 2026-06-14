# BrainBench — Public legal pages

Static Privacy Policy and Terms for Google Play (and other stores). Host these in a **public**
GitHub repo — your main `brainbench` app repo can stay private.

## Quick deploy (GitHub Pages)

1. Create a new **public** repo: `brainbench-legal`  
   https://github.com/new?name=brainbench-legal
2. Upload these four files to the repo root:
   - `index.html`
   - `privacy-policy.html`
   - `terms.html`
   - `README.md` (optional)
3. **Settings → Pages → Source:** branch `main`, folder `/ (root)` → Save.
4. After 1–2 minutes your URLs are live:

| Page | URL |
|------|-----|
| Landing | https://tharindud02.github.io/brainbench-legal/ |
| Privacy Policy | https://tharindud02.github.io/brainbench-legal/privacy-policy.html |
| Terms | https://tharindud02.github.io/brainbench-legal/terms.html |

Paste the **Privacy Policy** URL into Google Play Console → Policy → App content → Privacy policy.

## Deploy via git (alternative)

```bash
mkdir brainbench-legal
cd brainbench-legal
# copy the three HTML files here
git init
git add index.html privacy-policy.html terms.html README.md
git commit -m "Add BrainBench legal pages"
git branch -M main
git remote add origin https://github.com/tharindud02/brainbench-legal.git
git push -u origin main
```

Then enable Pages as in step 3 above.

## Play Console alignment

- **Data safety:** No data collected or shared (scores stay on-device only).
- **Ads:** No.
- **App access:** All functionality available without login.
