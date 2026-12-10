# Apple Seedling RGB–Thermal Dataset & Supplementary Tables

This repository provides sample data and supplementary tables for the study on plant RGB–thermal image registration and 3D temperature fusion.

## Contents

- `samples/2026-07-13/<plant_id>/`: Sample RGB frames (`rgb/`), raw thermal frames (`thermal_raw16/`), calibrated temperature maps (`thermal_temp_c/`), frame correspondence (`frame_pairs.csv`), metadata, and thermal point clouds (`point_cloud/`) for five apple seedlings (`R1L1`, `R1L2`, `R1L4`, `R2L1`, `R2L2`; 90 frame pairs per plant).
- `supplementary/`:
  - [Supplementary Table S1](supplementary/Supplementary_Table_S1.xlsx): 210 paired reference temperature records across 14 held-out plants.
  - [Supplementary Table S2](supplementary/Supplementary_Table_S2.docx): Per-plant sampled-leaf Dice scores across eight methods (14 plants).
- `samples.csv` & `checksums.sha256`: Sample inventory and SHA-256 checksums.

## Download

Image and point-cloud files are stored with **Git LFS**:

```bash
git lfs install
git clone https://github.com/doudou1314520/RGB-and-thermal-infrared-registered-image-dataset-of-apple-seedlings.git
cd RGB-and-thermal-infrared-registered-image-dataset-of-apple-seedlings
git lfs pull
```

## Access & Contact

This repository contains test samples, example outputs, and supplementary tables. Complete source code, foreground masks, annotations, and configuration files are available upon request: [doudouut872h@gmail.com](mailto:doudouut872h@gmail.com).
