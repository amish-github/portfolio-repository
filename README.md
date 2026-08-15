# AI4ALL-19D — Project Page

The public project page for **[AI4ALL-19D](https://github.com/josephodavis/AI4ALL-19D)**, a
5-class diabetic retinopathy severity classifier trained on the blended 2015 + 2019 fundus
image datasets.

- **Live demo of the model:** https://blindnessdetection.streamlit.app/
- **Code and training notebook:** https://github.com/josephodavis/AI4ALL-19D

No frameworks, no build step — plain HTML, CSS, and a little JavaScript, so it can be served
straight from GitHub Pages.

## Publishing

1. Push this repo to GitHub.
2. **Settings → Pages** → Branch: `main`, folder `/ (root)` → **Save**.
3. The site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or
   two, and updates on every push to `main`.

To preview locally, double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

## What's in here

```
├── index.html      ← all page content lives here
├── css/
│   └── style.css   ← palette at the top drives the whole page
├── js/
│   └── script.js   ← mobile menu, nav highlighting, footer year
└── assets/
    └── ben-graham-preprocessing.jpg   ← before/after preprocessing figure
```

## Editing

Everything is in `index.html`, in section order:

| Section | What it covers |
|---------|----------------|
| Hero | Headline, one-paragraph pitch, the four headline metrics |
| Overview | Why the problem is hard (ordinal + imbalanced), the five grades, what we built |
| Data | Dataset source, the 2015/2019 blend, leak-safe splitting, class balance bars |
| Approach | The five pipeline stages, preprocessing figure, shipped model config |
| Results | Headline metrics, per-grade table, confusion matrix, source breakdown, limitations |
| Demo | The Streamlit app + Grad-CAM, and commands to run everything locally |
| Credits | Acknowledgements and repo/demo links |

### The team byline

Team members are credited in the hero at the top of the page, as `<p class="hero-byline">` —
each name is a link to that person's GitHub. To add someone, copy one of the `<a>` tags and
its `&middot;` separator. Names are plain inline text, so the line wraps on its own at narrow
widths.

### If you retrain the model

Every number on the page comes from the final evaluation cell of `train_eval.ipynb`
(DeepCNN, 25 epochs, SORD σ=0.5). The page deliberately reports **only precision, recall, and
F1**, each averaged both unweighted (macro) and weighted — no accuracy, no kappa. If you
retrain, these are the places to update:

- Hero stats — macro F1, weighted F1, held-out image count
- Results → the two average cards (unweighted / weighted), which come straight from the
  `macro avg` and `weighted avg` rows of the sklearn classification report
- Results → the per-grade table and the confusion matrix
- The confusion matrix cells carry a `--v` inline value (the share of that row, 0–1) that
  drives the shading — update it alongside the count and percentage
- Results → "Crowd labels versus expert labels" cards, from the per-source classification
  reports, and the "honestly" findings below them

### Restyling

The palette lives in `:root` at the top of `css/style.css`. `--accent` sets the primary
colour; `--grade-0` through `--grade-4` set the severity ramp used by the grade chips,
distribution bars, and table dots. `--accent-rgb` must stay in sync with `--accent` — it
drives the confusion matrix shading.

## Note

The model is an educational project. It is not a medical device and must not be used for
diagnosis — the page states this in a banner and in the footer, and both should stay.
