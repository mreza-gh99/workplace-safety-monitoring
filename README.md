# RoadSight — Traffic Object Detection & Video Analytics

An end-to-end Computer Vision project focused on traffic object detection and video analytics using Deep Learning.

RoadSight aims to develop a complete object detection pipeline, covering dataset engineering, model fine-tuning, evaluation, video processing, and deployment.

## Project Objectives

- Detect and classify traffic objects in images and videos.
- Build a reliable dataset preparation and validation pipeline.
- Fine-tune YOLO models for traffic-related object detection.
- Evaluate model performance using standard object detection metrics.
- Develop video analytics capabilities.
- Prepare the system for deployment.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Object Detection | Ultralytics YOLO |
| Image & Video Processing | OpenCV |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Development Environment | VS Code |
| GPU Training | Google Colab |
| Version Control | Git & GitHub |
| Deployment | Docker |

## Dataset

BDD100K is currently being considered as the candidate dataset for this project.

Dataset licensing, suitability, annotation quality, and class distribution will be audited before adoption.

## Project Pipeline

1. Dataset Research and Selection
2. Data Exploration and Quality Assessment
3. Data Cleaning and Annotation Validation
4. Dataset Preparation
5. YOLO Model Selection and Fine-Tuning
6. Model Evaluation
7. Image and Video Inference
8. Traffic Video Analytics
9. Deployment and Documentation

## Installation

Clone the repository:

```bash
git clone https://github.com/mreza-gh99/roadsight-traffic-detection.git
cd roadsight-traffic-detection
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/Scripts/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Note: The current requirements file reflects the local CPU-based development environment. GPU training dependencies may differ.

## Project Structure

The repository structure is being developed and will be documented as the implementation progresses.

## Model Training

YOLO-based model training and fine-tuning are planned for subsequent development stages.

## Evaluation

Model performance will be assessed using appropriate object detection metrics, including:

- Precision
- Recall
- mAP@50
- mAP@50-95

## Video Analytics

Future development will include video processing, object tracking, and traffic-related analytics.

## Deployment

Docker-based deployment is planned for a later development stage.

## Development Roadmap

- [x] Repository and development environment setup
- [x] Core dependency installation
- [x] YOLO architecture initialization test
- [ ] Dataset research and licensing audit
- [ ] Dataset preparation and validation
- [ ] Model training and fine-tuning
- [ ] Model evaluation
- [ ] Video inference and analytics
- [ ] Object tracking
- [ ] Docker deployment

## License

This project is intended to be released under the MIT License.

The license applies to original project code. Dataset and third-party model licenses remain subject to their respective terms.