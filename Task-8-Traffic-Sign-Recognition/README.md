# Traffic Sign Recognition Using YOLOv8n

![Python](https://img.shields.io/badge/Python-3.13-blue)
![YOLOv8](https://img.shields.io/badge/Model-YOLOv8n-green)
![Computer Vision](https://img.shields.io/badge/Field-Computer%20Vision-orange)
![Elevvo](https://img.shields.io/badge/Program-Elevvo%20Pathways-purple)

## Project Overview

This project focuses on developing a traffic sign detection system using YOLOv8n (You Only Look Once), a lightweight object detection model.

The project uses the German Traffic Sign Detection Benchmark (GTSDB) dataset to train, evaluate, and compare three model configurations.

Three experiments were conducted to investigate the effects of baseline training, data augmentation, and higher input image resolution on detection performance.

## Objectives

- Prepare and preprocess the GTSDB dataset.
- Develop a traffic sign detection model using YOLOv8n.
- Investigate the impact of data augmentation.
- Evaluate the impact of higher image resolution.
- Compare model performance using precision, recall, mAP, and inference time.

## Dataset

**German Traffic Sign Detection Benchmark (GTSDB)**

- 506 annotated images
- 852 bounding-box annotations
- 43 traffic sign classes
- Original image resolution: 1360 × 800 pixels

The dataset was divided into:

| Split | Images |
|---|---:|
| Training | 354 |
| Validation | 76 |
| Testing | 76 |

The dataset was converted into YOLO annotation format.

## Experimental Configurations

| Experiment | Description | Image Size | Batch Size |
|---|---|---:|---:|
| Baseline | Standard YOLOv8n training | 960 | 8 |
| Experiment 2 | Data augmentation | 960 | 8 |
| Experiment 3 | Higher image resolution | 1280 | 4 |

## Test Performance

| Metric | Baseline | Experiment 2 | Experiment 3 |
|---|---:|---:|---:|
| Precision | 0.406 | 0.527 | **0.678** |
| Recall | 0.503 | 0.520 | **0.528** |
| mAP50 | 0.485 | 0.499 | **0.593** |
| mAP50-95 | 0.405 | 0.389 | **0.500** |
| Inference Time (ms) | **8.5** | 9.0 | 11.6 |

Experiment 3 achieved the strongest overall detection performance, with a precision of 0.678 and mAP50 of 0.593.

The improvement came with a modest increase in inference time.

## Evaluation and Visualizations

The project includes:

- Precision–Recall curve
- Precision–Confidence curve
- Recall–Confidence curve
- F1–Confidence curve
- Confusion matrix
- Normalized confusion matrix
- Model performance comparison
- Inference time comparison

## Technologies Used

- Python
- Google Colab
- PyTorch
- Ultralytics YOLOv8
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Repository Contents

- `Traffic_Sign_Recognition.ipynb` – Main implementation notebook.
- `README.md` – Project documentation.
- `visualizations/` – Selected evaluation charts and results.

## Limitations

The test dataset contains 76 images and 120 instances. The distribution of instances across the 43 classes is imbalanced, with some classes having very few examples.

The test set was also examined across multiple experiments, so it should be considered an exploratory holdout rather than a completely untouched final evaluation.

## Visualizations

### Model Performance Comparison

![Model Performance Comparison](visualizations/model_performance_comparison.png)

### Inference Time Comparison

![Inference Time Comparison](visualizations/inference_time_comparison.png)

## Conclusion

The project demonstrates the application of YOLOv8n to traffic sign detection. Experimental results show that increasing input resolution improved detection performance, although it also increased inference time.

Experiment 3 achieved the best overall test results among the three configurations.

## Author

**Samuel Boah**

Machine Learning Track – Elevvo Pathways

GitHub: [SAMBOAH95](https://github.com/SAMBOAH95)
