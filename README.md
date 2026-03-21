# GAI-YOLOv8 Dataset - Fish Target Detection in Sonar Images

This repository contains sonar image data (train/val/test splits) used in the paper "GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images". The dataset is provided to reproduce experiments and to train or evaluate precision-oriented fish target detection models.

## Paper

Find the full paper here:

[GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images — Fisheries Research (2026)](https://doi.org/10.1016/j.fishres.2026.107701)

Junfan Yao, Jianfeng Tong, Minghua Xue, Jungang Ma, et al., GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images. Fisheries Research 296, 107701 (2026). https://doi.org/10.1016/j.fishres.2026.107701

## Citation

If you use this dataset in your work, please cite the paper above. Example citation formats:

MLA: Yao, Junfan, Tong, Jianfeng, Xue, Minghua, Ma, Jungang, et al., "GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images." Fisheries Research 296 (2026): 107701.

GB/T 7714: Yao Junfan, Tong Jianfeng, Xue Minghua, Ma Jungang, et al. GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images[J]. Fisheries Research, 2026, 296: 107701.

APA: Yao, J., Tong, J., Xue, M., Ma, J., et al. (2026). GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images. Fisheries Research, 296, 107701. https://doi.org/10.1016/j.fishres.2026.107701

BibTeX:

```
@article{yao2026gaiv8,
  title={GAI-YOLOv8: A precision-oriented detection algorithm for identifying fish targets in sonar images},
  author={Yao, Junfan and Tong, Jianfeng and Xue, Minghua and Ma, Jungang and others},
  journal={Fisheries Research},
  volume={296},
  pages={107701},
  year={2026},
  doi={10.1016/j.fishres.2026.107701},
  url={https://doi.org/10.1016/j.fishres.2026.107701}
}
```

---

## Model Configuration

The model architecture configuration file is [GAI-YOLOv8.yaml](./model/GAI-YOLOv8.yaml). Key model features:

- **Backbone**: Enhanced YOLOv8 with Ghost, Dynamic Conv, and C2f_GhostDynamicConv modules
- **Head**: Zoom_cat, ScalSeq, and attention mechanisms for precision-oriented detection
- **Classes**: Single class (fish targets) in sonar images
- **Output Levels**: P2/4, P3/8, P4/16, P5/32 multi-scale feature fusion

View the detailed network structure in `model/GAI-YOLOv8.yaml`.

## Notes:

- The dataset folders (`dataset/images/`) contain train/val/test splits. Image data is organized by split for direct use with YOLOv8 pipelines.
- Model configuration preserves custom modules: C2f_GhostDynamicConv, Zoom_cat, ScalSeq for improved detection precision.
- If you adapt or redistribute portions of the dataset, please keep this citation and the original license (if any) intact.
