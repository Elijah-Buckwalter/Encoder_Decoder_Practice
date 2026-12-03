# Encoder-Decoder Practice

Exploratory encoder-decoder experiments completed prior to joining my first research lab to demonstrate foundational representation-learning skills without prior formal coursework.

## Overview

The goal of this project was to train two distinct encoder-decoder models that learn targeted invariances in their latent spaces:

1. **Color-Invariant Model** — Groups representations by underlying structure/shape rather than color variations.
2. **Shape-Invariant Model** — Groups representations by color characteristics rather than geometric shape.

To verify that each model learned the intended feature space, I evaluated nearest-neighbor retrieval on query images for both architectures.

---

## Latent Space Visualizations

### 1. Color-Invariant Model
![Color-Invariant Latent Space Scatter Plot](Color_model/scatter_only.png)

### 2. Shape-Invariant Model
![Shape-Invariant Latent Space Scatter Plot](Shape_model/Results/shape_scatter.png)

---

## Nearest-Neighbor Retrieval Results

### 1. Color-Invariant Nearest Neighbors
![Color-Invariant Query Nearest Neighbors](Color_model/query_neighbors.png)

### 2. Shape-Invariant Nearest Neighbors
![Shape-Invariant Query Nearest Neighbors](Shape_model/Results/shape_neighbors.png)

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `Color_model/` | Color-invariant encoder-decoder model, latent scatter plot, and nearest-neighbor results |
| `Shape_model/Results/` | Shape-invariant encoder-decoder results, latent scatter plot, and nearest-neighbor visualizations |