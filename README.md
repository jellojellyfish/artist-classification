# Learning the Artist’s Signature

This MIT 6.7960 project compares a color palette baseline, ResNet‑18, and DeiT‑Tiny on paintings by ten Renaissance and Baroque artists. It tests how predictions change when the same artworks are shown in grayscale.

[Open the notebook in Google Colab](https://colab.research.google.com/github/jellojellyfish/artist-classification/blob/main/artist-classification.ipynb) and choose **Runtime → Run all**. The notebook downloads and verifies the dataset, extracts features for the RGB and grayscale versions, then fits and evaluates the classifiers. GPU runtimes speed up feature extraction. CPU runtimes work too.

- `artist-classification.ipynb` runs the full analysis and draws the figures.
- [data/manifest.json](data/manifest.json) has the artwork IDs, artist labels, fold assignments, and source links. Labels are based on [Wikidata](https://www.wikidata.org/).
- `data/images-01.zip` through `data/images-09.zip` hold the exact 681 JPEG inputs used in the experiment. These are resized reproductions. Each entry in the manifest links to its Wikimedia Commons file page for the original source, attribution, and license information.

All three evaluation conditions use the same four grouped folds. Related artwork views are kept together.
