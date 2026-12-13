---
title: "Graph-Transformer Multi-Task Learning for Lymph-Node Metastasis Detection and Staging"
short: Graph Transformer
authors: [M. Acerbis, S. R. Dabbagh]
venue: Under Publication
aboutHide: true # listed as a project on the About page
film: /videos/Graph_WSI.html
poster: ../../assets/images/film-graph-wsi.jpg
order: 1
---

- Whether breast cancer has spread to the lymph nodes guides treatment, but checking slides by hand is slow and small metastases are easy to miss.
- Whole-slide images are far too large for standard networks; here each slide becomes a graph of tissue tiles, which keeps the spatial layout of the tumor.
- One multi-task graph transformer detects metastasis and estimates its stage at the same time, trained with a loss that handles incomplete clinical labels.
- Tested on hospitals not seen in training, this can support pathologists with faster, more consistent staging.
