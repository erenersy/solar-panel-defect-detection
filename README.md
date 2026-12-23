
# Solar Panel Defect Detection

A comparative deep learning study for detecting photovoltaic panels and surface defects using YOLO-based object detection models.

## Project Overview

This project compares three YOLO architectures to evaluate their performance in solar panel defect detection under field imaging conditions.

## Dataset

[Roboflow Solar Panel Detection – Version 7](https://universe.roboflow.com/solar-panel-iewzf/solar-panel-w3f7s/dataset/7)

- Training images: 7,149
- Validation images: 512
- Test images: 322
- Total images after preprocessing: 7,983

### Detection Classes

- Defective
- Dust
- Non Defective
- Physical Damage
- Snow

## Methodology

- Polygon-to-bounding-box annotation conversion
- Cross-split duplicate detection and filtering
- Comparative training under consistent experimental settings
- Hyperparameter optimization
- Independent test set evaluation
- Grad-CAM explainability analysis

## Model Comparison

Validation results:

| Model | Precision | Recall | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|
| YOLOv8s | 0.6411 | 0.5885 | 0.6043 | 0.4039 |
| YOLO11s | 0.6152 | 0.5837 | 0.5975 | 0.4099 |
| YOLO26s | 0.6877 | 0.5867 | 0.6118 | 0.4161 |
| YOLO26s (Optimized) | 0.6614 | 0.5753 | 0.6244 | **0.4273** |

## Final Test Results

Optimized YOLO26s achieved the following results on 322 test images:

| Metric | Score |
|---|---:|
| Precision | 0.7257 |
| Recall | 0.6459 |
| mAP50 | 0.6499 |
| mAP50-95 | 0.4525 |

The Non Defective class achieved an AP50 of 0.976, while Physical Damage remained the most challenging class with an AP50 of 0.281.

## Explainable AI

Grad-CAM was applied to examine the model's spatial responses and investigate challenging physical damage detection examples.

## Technologies

- Python
- PyTorch
- Ultralytics
- Roboflow
- OpenCV
- Matplotlib
- Google Colab
- NVIDIA Tesla T4 GPU

## Getting Started

1. Open the Jupyter notebook in Google Colab.
2. Select a GPU runtime.
3. Add your Roboflow API key to Colab Secrets as `ROBOFLOW_API_KEY`.
4. Run the notebook cells sequentially.

## Project Files

- [Jupyter Notebook](solar_panel_detection.ipynb)
- [Academic Research Paper (Turkish)](research_paper.pdf)

## Author

Eren Ersoy  
Computer Engineering  
Sivas Cumhuriyet University
