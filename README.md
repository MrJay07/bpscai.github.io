# BPSC Prelims Intelligence (static site)

Static build of the BPSC Prelims PYQ analysis & prediction website, published with GitHub Pages.
**Do not edit these files by hand.** They are generated from the main project by `pipeline/build_static_site.py`.

* Live site: `https://<your-username>.github.io/bpsc-prelims-site/`
* Questions: BPSC Prelims papers (38th-71st). Answers are the source book's key, not BPSC's official key.
* The source book's explanations are deliberately left out of this public build.
* Hindi text is an AI translation, not BPSC's official Hindi wording. AI notes and AI practice questions are labelled.
* Probabilities are model estimates with backtested accuracy shown on the site; they are not guarantees.

## Updating

In the main project:

```powershell
python -I pipeline/build_static_site.py
```

Then in this folder:

```powershell
git add -A
git commit -m "Update site"
git push
```

GitHub Pages settings: Settings -> Pages -> Source: Deploy from a branch -> `main` / `(root)`.
