# -CT-MRI-Medical-Image-Fusion-dl-project-
 Unsupervised Fusion Framework: Designed a transformer-based CT-MRI fusion pipeline using dual frozen
MAE-ViT-Small encoders with 12-layer dual-gate APFM fusion and a trainable ViT decoder, achieving an overall
score of 0.656, competitive with the Mask-DiFuser (IEEE TPAMI 2026) baseline of 0.651 — without any ground
truth labels or diffusion backbone.
◦ Architecture & Loss Design: Engineered a dual-gate APFM module with independent per-modality channel
and spatial attention to eliminate zero-sum bias, paired with a composite unsupervised loss (intensity, SSIM,
MS-SSIM, max-edge gradient, dynamic modality weighting), achieving PSNR CT of 30.69 dB and SSIM MEAN of
0.805, surpassing the diffusion-based baseline on both metrics.
