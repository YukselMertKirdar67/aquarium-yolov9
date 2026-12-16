# Object Detection with YOLOv9 — Aquarium Dataset

Fine-tuning a COCO-pretrained **YOLOv9s** model (Ultralytics) on the
[Aquarium](https://universe.roboflow.com/brad-dwyer/aquarium-combined) dataset from Roboflow Universe.
Deep Learning course, Assignment 2.

## Results

| Split | mAP@50 | mAP@50–95 |
|---|---|---|
| Validation | 0.787 | 0.499 |
| Test | **0.817** | **0.508** |

- Best class: **jellyfish** (validation mAP@50 = 0.950)
- Worst class: **puffin** (validation mAP@50 = 0.624)
- Most common error: sharks predicted as fish (14%)

![Predictions on test images](assets/test_predictions.png)

## Dataset

- 638 images, 4,817 objects, 7 classes: fish, jellyfish, penguin, puffin, shark, starfish, stingray
- Split: 448 train / 127 validation / 63 test
- Strongly imbalanced: fish ≈59% of the training objects, starfish ≈2%

![Training images with ground-truth boxes](assets/train_samples.png)

## Training setup

| Setting | Value |
|---|---|
| Model | YOLOv9s, COCO-pretrained (7.17M parameters, 26.7 GFLOPs) |
| Epochs | 50 (early stopping patience = 15) |
| Batch size | 16 |
| Image size | 640 × 640 |
| Optimizer | AdamW, lr0 = 0.001, cosine decay |
| Hardware | NVIDIA Tesla T4 (Google Colab), ≈10 min |

The best checkpoint is selected on the validation set; the test set is used only for the final evaluation.

## Evaluation

| Loss curves | Precision–Recall curve |
|---|---|
| ![Loss curves](assets/loss_curves.png) | ![PR curve](assets/pr_curve.png) |

![Confusion matrix](assets/confusion_matrix.png)

## Repository contents

| File | Description |
|---|---|
| `aquarium_yolov9.ipynb` | Executed notebook: data preparation, training, evaluation and inference |
| `report.pdf` | PDF export of the notebook (submitted report) |
| `assets/` | Figures used in this README |
| `requirements.txt` | Python dependencies |

## How to run

1. Open `aquarium_yolov9.ipynb` in Google Colab and select a GPU runtime (*Runtime → Change runtime type → T4 GPU*).
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a free Roboflow account, copy your API key (*Settings → API Keys*) and paste it into the download cell
   in place of `"********"`.
4. Run all cells.
