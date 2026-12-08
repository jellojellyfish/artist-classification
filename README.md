# Learning the Artist’s Signature

This MIT 6.7960 project compares a color palette baseline, ResNet‑18, and DeiT‑Tiny on paintings by ten Renaissance and Baroque artists. It tests how the predictions change when the same artworks are shown in grayscale.

[Open the notebook in Google Colab](https://colab.research.google.com/github/jellojellyfish/artist-classification/blob/main/artist-classification.ipynb). Choose **Runtime → Run all** to refit the classifiers and reproduce the results. The notebook downloads and verifies the dataset automatically. The default run uses CPU and precomputed features.

- `artist-classification.ipynb` runs the analysis and draws the figures.
- `artist-classification-data.zip` contains the manifest for 681 artworks, their RGB and grayscale feature arrays, and five example thumbnails. The manifest includes artwork IDs, artist labels, fold assignments, and links to the source images on Wikimedia Commons. Labels are based on [Wikidata](https://www.wikidata.org/).

All three conditions use the same four grouped folds. Related artwork views are kept in the same fold.
