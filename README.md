# Where Echoes Agree

Code for *Where Echoes Agree: Cross-Scan Self-Distillation for Label-Efficient 3D Ultrasound Segmentation*.

3D thyroid ultrasound protocols often record the same lobe several times, but only one sweep gets an expert label. We use the unlabeled repeats during training in two ways:

- **Cross-scan self-distillation (SD):** the sweeps are aligned by label-free rigid registration, and the network learns to predict the features of the other sweep at every voxel the two share.
- **LP-gate:** the expert label is copied onto the patient's other sweeps, a second nnU-Net is trained on them, and at test time it removes predicted objects it does not cover.

A new patient still needs one scan. On 10 unseen SegThy volunteers, Dice rose from 0.700 to 0.809 with one labeled patient and from 0.733 to 0.841 with two.

## What is here

`all_results.ipynb` recomputes every number reported in the paper from the saved predictions of the experiment notebooks: Dice, HD95, ASSD, precision, recall, volume error and object counts, with paired patient-bootstrap confidence intervals. Its check cell compares each recomputed mean with the reported value (78 of 78 match).

The training notebooks (registration, pretraining, fine-tuning, MAE and self-training comparisons) will be added.

## Data

The data are not included. The notebooks use the public SegThy dataset (Krönke et al., *PLOS ONE*, 2022, https://doi.org/10.1371/journal.pone.0268550), resampled to 0.48 mm.

## Setup

All experiments ran on Kaggle (NVIDIA T4) with nnU-Net v2 (3d_fullres, 50 epochs). `all_results.ipynb` is CPU-only. Input paths point to Kaggle notebook outputs; `<owner>` stands for the Kaggle account name.

## Citation

Paper under review. Citation will be added.
