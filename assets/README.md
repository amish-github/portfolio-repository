# Assets

Images used by `index.html`.

| File | Used in | Source |
|------|---------|--------|
| `ben-graham-preprocessing.png` | Approach → "Preprocessing, before and after" | Cropped from `ben_graham_preview.png` in the [AI4ALL-19D repo](https://github.com/josephodavis/AI4ALL-19D) |

To regenerate that figure after changing the preprocessing, run
`python preprocess_ben_graham.py --sample 12` in the project repo, then crop the top of the
resulting `ben_graham_preview.png` and save it here under the same filename. It is the
heaviest asset on the page (~800 KB), so if load time ever matters, re-encoding it as JPEG is
the first thing to try.

Good candidates to add next: a Grad-CAM screenshot from the Streamlit app, and the
`deepcnn_loss_curves.png` / `deepcnn_confusion_matrix.png` plots the training run writes.
Reference them from `index.html` like this:

```html
<figure class="figure">
  <img src="assets/grad-cam-example.jpg" alt="Grad-CAM heatmap over a fundus photograph" />
  <figcaption>What the model looked at when it called this retina Moderate.</figcaption>
</figure>
```
