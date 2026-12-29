# SmartInspect | AI-Powered Container Inspection System

**Bachelor's Graduation Project — Data Science, University of Jeddah**

SmartInspect is a computer vision system designed to automate the identification of surface damage on shipping containers. It combines deep learning, image analysis, a web-based inspection dashboard, and automated PDF reporting to support inspectors in ports and logistics environments.

![SmartInspect analytics dashboard](assets/dashboard.png)

## Problem Statement

Traditional container inspection depends heavily on manual visual assessments. This process can be time-consuming, inconsistent, and prone to human error, especially when large numbers of containers need to be inspected.

SmartInspect was developed to help inspectors identify visible damage, standardize inspection documentation, and make data-driven decisions.

## Project Objectives

- Automatically detect and classify visible container surface defects.
- Compare deep learning architectures for object detection, semantic segmentation, and image classification.
- Provide visual inspection results with damage locations and confidence scores.
- Present inspection statistics through an interactive web dashboard.
- Generate structured PDF inspection reports automatically.

## Dataset

The initial dataset consisted of **24,018 images** collected from four Roboflow Universe datasets.

| Dataset | Images |
| --- | ---: |
| [Thanh — Container Damage](https://universe.roboflow.com/thanh-fscay/container-damage-hmv17/dataset/1/images) | 11,017 |
| [Project-5HRXK — Container Damage](https://universe.roboflow.com/project-5hrxk/container-damage-xh9l0) | 992 |
| [Aria — Container Damage](https://universe.roboflow.com/aria-4ivto/container-damage-262ey) | 5,787 |
| [MyTrux — Container Damage Detection](https://universe.roboflow.com/mytrux-qiv3s/container-damage-detection-evwxq/dataset/4) | 6,222 |
| **Total** | **24,018** |

The images represent different container surfaces, viewing angles, lighting conditions, and operational environments. Bounding-box annotations were consolidated into a common YOLO-format label scheme:

- Scratch
- Dent
- Hole
- Rust
- General container damage

Intact surfaces were also considered in the wider modeling work.

![Examples from the combined dataset](assets/dataset-samples.png)

## Methodology

### 1. Data Understanding and Exploratory Data Analysis

- Analyzed damage class distributions, image dimensions, and aspect ratios.
- Examined the number and spatial distribution of objects per image.
- Identified class imbalance, annotation inconsistencies, and potential data-quality problems.

![Damage class distribution](assets/class-distribution.png)

### 2. Data Cleaning and Preprocessing

- Merged image datasets and standardized annotation classes.
- Identified and removed approximately 2,500 duplicate images using hash-based comparison.
- Identified approximately 6,000 images without labels for separate review and annotation.
- Removed low-quality images and invalid or excessively small bounding boxes.
- Standardized image formats and applied resizing and normalization.
- Applied image augmentation, including flipping, rotation, brightness adjustment, and Gaussian noise.
- Used a stratified 70/20/10 train, validation, and test splitting strategy based on the dominant damage class.

![Image augmentation examples](assets/augmentation.png)

### 3. Deep Learning Models

Five architectures were investigated:

| Model | Computer Vision Task | Purpose |
| --- | --- | --- |
| YOLOv11 | Object detection | Locate and classify visible damage using bounding boxes |
| YOLOv12 | Object detection | Evaluate an alternative YOLO architecture |
| YOLO-NAS-L | Object detection | Investigate detection with class rebalancing |
| DeepLabV3 (ResNet50 backbone) | Semantic segmentation | Predict damage classes at the pixel level |
| ResNet18 | Image classification | Classify container condition using learned visual features |

The detection models were evaluated using precision, recall, and mean Average Precision (mAP). The final deployed prototype uses YOLOv11; segmentation and classification were additional experimental tracks.

## Model Performance

The following detection results are reported in the graduation project:

| Model | Precision | Recall | mAP@50 |
| --- | ---: | ---: | ---: |
| **YOLOv11** | **75.10%** | 67.62% | **71.24%** |
| YOLOv12 | 62.30% | 53.10% | 55.20% |
| YOLO-NAS-L | 7.50% | **84.60%** | 40.36% |

**YOLOv11 was selected for deployment** because it achieved the highest reported precision and mAP@50 among the evaluated object detection models, while maintaining a useful balance between precision and recall. Its reported mAP@50–95 was 40.55%.

YOLO-NAS-L achieved the highest recall, but its low precision indicated a large number of false positives. YOLOv12 showed moderate detection performance.

### Training Results

YOLOv11 was trained for 100 epochs using 640 × 640 input images, a batch size of 16, the AdamW optimizer, and an initial learning rate of 0.0005.

![YOLOv11 training and validation metrics](assets/yolov11-training-curves.png)

### Damage Detection Examples

![YOLOv11 bounding-box predictions on container images](assets/yolov11-predictions.jpeg)

## System Architecture

The developed prototype connects an HTML-based inspection dashboard to a Python Flask backend serving the trained YOLOv11 model.

1. The inspector uploads a container image through the web interface.
2. The image is sent to the Flask REST API.
3. YOLOv11 performs inference and identifies visible damage.
4. Pillow draws color-coded bounding boxes on detected regions.
5. The backend returns the annotated image, damage classes, and confidence scores in a JSON response.
6. The dashboard displays inspection results and updates statistics.
7. A structured PDF inspection report can be generated.

![SmartInspect deployment pipeline](assets/system-architecture.png)

The prototype backend was hosted in Google Colab and exposed through ngrok for browser-based testing.

## Web Dashboard

The web application includes:

- **New Inspection:** image upload, AI-based analysis, detected damage locations, and per-defect confidence scores.
- **Analytics Dashboard:** total inspections, clean and damaged containers, damage-type distributions, and inspection history.
- **Inspection History:** review previous inspection records stored locally in the browser.
- **Inspector Profile:** inspector information.

The dashboard screenshot at the top shows an example inspection session, not verified port-wide operational statistics.

## Automated PDF Reporting

The system uses jsPDF to generate inspection reports containing:

- Container ID and inspection date
- Inspection status (clean or damaged)
- Total detected damages
- Damage types and confidence scores
- Annotated container image

<img src="assets/sample-inspection-report.png" alt="Sample SmartInspect PDF inspection report" width="500">

## My Contribution — Hams Nasser Binmahfooz

My primary responsibility was the semantic segmentation component of SmartInspect. I worked on a DeepLab-based PyTorch pipeline with a pretrained ResNet50 backbone to investigate pixel-level identification of container damage.

My work focused on:

- Preparing and processing images and segmentation masks.
- Implementing the DeepLab semantic segmentation training pipeline.
- Configuring data loading, image and mask transformations, and model training.
- Exploring pixel-level predictions across six output classes, including intact surfaces.
- Evaluating segmentation predictions through visualizations and classification metrics.

This experimental track explored more detailed damage localization beyond bounding-box detection. The final report does not provide a comparable segmentation score, so no numerical claim is made here.

## Technologies and Tools

| Category | Tools |
| --- | --- |
| Programming | Python, JavaScript, HTML |
| Deep Learning | PyTorch, TorchVision, Ultralytics, YOLO, DeepLabV3, ResNet18 |
| Image Processing | OpenCV, Pillow, NumPy |
| Data Analysis and Visualization | Pandas, Matplotlib, Seaborn, scikit-learn |
| Dataset Sources | Roboflow Universe |
| Development and Training | Google Colab, Kaggle Notebooks, Jupyter Notebook |
| Backend and Connectivity | Flask, REST API, ngrok |
| Reporting | jsPDF |
| Browser Storage | localStorage |

## Limitations and Future Improvements

- Increase dataset diversity and address underrepresented damage categories.
- Improve detection of small or visually subtle defects.
- Further evaluate segmentation and classification experiments.
- Validate the system with live port-camera or drone imagery.
- Improve deployment reliability and scalability for operational environments.

SmartInspect is an academic prototype intended to support human inspection. Its real-world operational performance has not been fully validated, and it does not replace certified inspectors.

## Project Team

| Team Member |
| --- |
| Hams Nasser Binmahfooz |
| Tala Mohammednashat Qattan |
| Ruba Hassan Alzahrani |
| Dima Mashhour Hakeem |
| Aseel Safi Basnawi |

**Supervisor:** Dr. Heba Fasihuddin  
**University:** University of Jeddah — Faculty of Computer Sciences & Engineering  
**Degree:** Bachelor's in Data Science

## Repository Scope

This repository serves as a portfolio showcase of the graduation project and presents the methodology, model evaluation, system architecture, and prototype screenshots. Source code, model weights, full datasets, and the complete academic report are not included. This repository is not a runnable deployment.

Dataset ownership remains with the original dataset providers. Project materials are credited to the SmartInspect graduation project team.
