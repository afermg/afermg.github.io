+++
title = "A Compression Baseline for Image-Based Profiling"
author = ["Alan"]
date = 2026-11-28T16:11:00-05:00
tags = ["compression", "baselines", "cellpainting", "jump"]
categories = ["post"]
draft = false
+++

Recently I've been exploring the connection between data compression and deep learning, inspired by a blog post showing how [gzip can be used as a language model](https://nathan.rs/posts/gzip-lm/). That got me wondering what a compressor could tell us about microscopy images.

In our recent [work](https://arxiv.org/pdf/2608.07632), we compared ways to turn microscopy images into embeddings. We used two simple baselines to ask whether the models were learning something beyond basic image features. The first was cell count, which a colleague showed can help [predict outcomes in some assays](https://www.nature.com/articles/s41467-026-68725-5). The second was a randomly initialised vision transformer, which extracts features without training.

Cell count requires segmentation. Can a fast, segmentation-free descriptor beat cell count on JUMP-lite?

I reused the JPEG-XL codec from my JUMP-lite work. The Cell Painting images have five fluorescence channels highlighting different cellular structures. When neighbouring pixels make a pixel easy to predict, the codec can usually encode it with fewer bits. I divide the encoded size in bits by the number of pixels to get bits per pixel (bpp).

For the benchmark I drop the four least significant bits before encoding. JPEG-XL runs in lossless mode on those values, with the encoder set to effort 1. Unlike cell count, bpp doesn't require segmentation.

{{< figure src="/images/compression-baseline-example-images.png" caption="<span class=\"figure-number\">Figure 1: </span>JPEG-XL bits per pixel for three microscopy images." width="100%" >}}

The cell-rich examples are harder to compress than the background example. But needing more bits doesn't necessarily mean an image contains more biological signal. To see what bpp tracks, I compared it with cell count and intensity across JUMP-lite wells.

<div class="table-caption">
  <span class="table-number">Table 1:</span>
  Spearman correlations with summed bpp.
</div>

| Metric     | Within plate (median) | Pooled (raw) | Pooled (DMSO z-score) |
|------------|-----------------------|--------------|-----------------------|
| cell count | 0.65                  | -0.29        | 0.59                  |
| intensity  | 0.99                  | 0.89         | 0.98                  |

I sum bpp across the five channels and average their log-transformed mean intensities.

Cell count correlates positively with bpp on a typical plate, but the sign flips when I pool wells without standardising (reminds me of [Simpson's paradox](https://en.wikipedia.org/wiki/Simpson%27s_paradox)). It turns positive again when I z-score the extracted well-level features (bpp, cell count and intensity) against DMSO control wells on each plate before pooling. The z-score is applied to the features. Intensity tracks bpp more closely in all three comparisons, which makes it an important baseline in its own right.

I use our [mAP framework](https://www.nature.com/articles/s41467-025-60306-2) to measure phenotypic activity (PA) and phenotypic consistency (PC). Activity asks whether a profile retrieves replicates of the same perturbation over negative controls. Consistency asks whether different perturbations with the same annotated target retrieve one another. I report mean normalised average precision (nAP) for both tasks; higher is better.

Borrowing from _Anna Karenina_: do families made unhappy in the same way resemble one another more than they resemble happy families? That's activity. Consistency takes the analogy a step further: if two families are unhappy for the same reason, do they resemble one another even if they got there in different ways?

First, let's quantify how much signal we capture from each of the baselines, as well as what happens if we correct for cell count, or cell count and intensity:

<div class="table-caption">
  <span class="table-number">Table 2:</span>
  JUMP-lite retrieval: simple baselines.
</div>

| Baseline (#features)                 | Activity | Consistency |
|--------------------------------------|----------|-------------|
| random                               | -0.056   | -0.001      |
| cell count (2)                       | 0.220    | 0.011       |
| mean intensity (5)                   | 0.296    | 0.012       |
| bits/px (5)                          | 0.291    | 0.013       |
| bits/px − cell count (5)             | 0.248    | 0.008       |
| bits/px − cell count − intensity (5) | 0.104    | 0.005       |

I report the best normalisation for each baseline. Intensity and bpp use one feature per channel; Cellpose-SAM supplies the nuclei and cell counts.

The random baseline here uses random vectors. Mean intensity and bpp both beat cell count on activity, but all three score similarly on consistency. Beating cell count alone doesn't rule out a model relying on simple cues like brightness or compressibility.

Since bpp is quick to calculate on a CPU, can we get more out of it than one number per channel? I combined three sets of features:

-   **Multiscale bpp (20):** Encode the whole image in each channel at full, half, quarter and eighth resolution.
-   **Cross-channel residual bpp (20):** At half resolution, predict one channel from another with a linear fit and encode what's left over. Each ordered pair gives one feature.
-   **Tile bpp statistics (25):** At full resolution, compute bpp for non-overlapping 128×128 tiles. For each channel, take the mean, standard deviation and 10th, 50th and 90th percentiles across tiles.

For comparison, I include MorphEM and `cp_measure`, which computes CellProfiler-style features. MorphEM was the best-performing learned model in [JUMP-lite](https://arxiv.org/html/2608.07632v3#S3.SS4), and it ranked alongside the paper's CellProfiler reference at the top of the comparison on uncompressed images.

<div class="table-caption">
  <span class="table-number">Table 3:</span>
  JUMP-lite retrieval and runtime.
</div>

| Profile (#features)                                  | Activity | Consistency | CPU          | CPU Numba   | GPU       |
|------------------------------------------------------|----------|-------------|--------------|-------------|-----------|
| cell count (2)                                       | 0.220    | 0.011       | seg          | -           | seg       |
| mean intensity (5)                                   | 0.296    | 0.012       | 2.0          | 0.31        | 0.029     |
| compression profile (65)                             | 0.304    | 0.019       | 115          | 31          | 4.9       |
| profile + intensity (70)                             | 0.327    | 0.022       | 117          | 31.5        | 4.9       |
| profile + intensity + cell count (72)                | 0.335    | 0.022       | 117 + seg    | 31.5 + seg  | 4.9 + seg |
| [`cp_measure`](https://github.com/afermg/cp_measure) | 0.570    | 0.049       | 20,500 + seg | 2,200 + seg | -         |
| [MorphEM](https://huggingface.co/CaicedoLab/MorphEm) | 0.547    | 0.053       | -            | -           | 25        |

Times are in ms/site. For compression features, CPU uses the JPEG-XL encoder on one core; CPU Numba and GPU estimate bpp on one core and one H100, respectively. "seg" adds Cellpose-SAM segmentation (about 127 s/site on 16 CPU threads or 2.1 s/site on one H100).

Each row uses its best normalisation and TVN settings, except the 72-feature row, which reuses the 70-feature settings. For details on the profile-processing pipeline, see [Section S1.6.5 of the JUMP-lite paper](https://arxiv.org/html/2608.07632v3#A1.SS6.SSS5).

The compression-plus-intensity profile beats cell count on both tasks without segmentation. With the same normalisation and TVN settings, adding cell count raises activity nAP from 0.327 to 0.335; consistency stays at 0.022 to three decimal places.

I used JPEG-XL, but a different codec might pick up different image features. I found this [example](https://fsja.univagora.ro/jour/index.php/ijccc/article/view/7478) of researchers using multiscale compression alongside a learned representation. The question I'd like to test next: Does compressibility still add signal when we use single cells?


## Takeaways {#takeaways}

-   On JUMP-lite, a profile built from brightness and compressibility gives learned profiles a stronger baseline to beat.
-   The profile runs on a CPU and needs neither segmentation nor a learned encoder.
-   I packaged the descriptors in [Mide](https://github.com/afermg/mide), available on [PyPI](https://pypi.org/project/mide/).
