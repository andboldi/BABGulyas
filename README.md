# BABGulyas

## Team
| Name | Neptun code |
| --- | --- |
| Boldizsár Andacs | GLOQ14 |
| Gréta Balogh| IWUZHO |
| Benedek Biebel | DKZ5GH |
| Attila Faragó | NJGAJY |

This project aims to solve the problem proposed in the Urban Elements ReID Challenge 2026: the visual re-identification of urban infrastructure and traffic signs. The task is to match images of the exact same physical object taken under varying lighting, camera angles, and weather conditions. Because standard signs share identical designs, the model cannot rely on general object categories; it must instead detect unique visual signatures like surface wear, scratches, stickers, and mounting hardware. For each query image, the system searches an unindexed gallery database and returns the top 100 candidate matches, evaluated by mean Average Precision (mAP). The primary goal is help automate municipal asset tracking and street infrastructure maintenance.


The complete re-identification model is implemented in UREID_full_solution.ipynb. The notebook can be executed in Google Colab or any local Jupyter environment.
**`UREID_full_solution.ipynb`** – Contains the complete re-identification pipeline, covering the following steps:
- Dataset download and preparation
- Data analysis and visualization
- Training, validation and test set split
- Image preprocessing and data loading
- Implementation of a Part-Aware Transformer based on a pretrained ViT-B/16 backbone
- Model training using cross-entropy and batch-hard triplet losses
- Performance evaluation using Rank-1, Rank-5, Rank-10 metrics and mAP@100
- Local testing
