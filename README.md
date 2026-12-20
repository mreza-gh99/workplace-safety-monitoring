# Workplace Safety Monitoring

**Computer Vision-Based Workplace Safety & PPE Monitoring System**

## 1. Project Overview

Workplace Safety Monitoring is a Computer Vision project designed to detect workers, identify Personal Protective Equipment (PPE), and analyze safety compliance in workplace environments using Deep Learning.

The project aims to develop an end-to-end Computer Vision pipeline rather than simply running a pretrained object detection model.

It covers the complete engineering workflow, including dataset auditing, annotation, data preparation, model training, evaluation, multi-object tracking, video analytics, and deployment.

## 2. Project Objectives

- Detect workers and relevant PPE equipment in workplace environments.
- Identify safety equipment such as helmets and safety vests.
- Analyze PPE compliance by associating detected equipment with individual workers.
- Track workers across consecutive video frames.
- Identify and record potential safety violations.
- Generate structured safety analytics and reports.
- Develop a reproducible and deployable Computer Vision application.

## 3. Technology Stack

- Python
- PyTorch
- Ultralytics YOLO
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Git and GitHub
- Docker

## 4. Development Environment

- Operating System: Windows 11
- IDE: Visual Studio Code
- Python: 3.14
- Virtual Environment: `.venv`
- Local Development: CPU
- Model Training: Google Colab GPU

## 5. System Pipeline

1. Dataset Collection and Auditing
2. Annotation and Data Preparation
3. Object Detection Model Development
4. Model Training and Fine-Tuning
5. Model Evaluation and Error Analysis
6. Multi-Object Tracking
7. PPE Compliance Analysis
8. Workplace Safety Event Detection
9. Video Analytics and Reporting
10. Deployment with Docker

## 6. Project Scope

**Target Scenario:** Fixed-Camera Workplace Monitoring

**Core Tasks:**
- Object Detection
- Multi-Object Tracking
- PPE Detection
- PPE Compliance Analysis
- Safety Event Monitoring

The exact detection classes and dataset will be determined after dataset research and annotation analysis.

## 7. Dataset

**Status: Not Selected**

Potential datasets will be evaluated based on:

- Annotation quality
- Class coverage
- Image and video diversity
- License and usage restrictions
- Suitability for fixed-camera monitoring
- Compatibility with YOLO training

No dataset is considered finalized at this stage.

## 8. Model Development

The project will use the Ultralytics YOLO framework with PyTorch.

The development process will include:

- Pretrained model evaluation
- Dataset-specific fine-tuning
- Detection performance evaluation
- Error analysis
- Model improvement

## 9. Video Analytics

The video processing pipeline will use OpenCV and object tracking methods to:

- Process workplace video streams
- Detect and track workers
- Analyze PPE compliance
- Identify potential safety violations
- Generate safety statistics and reports

## 10. Deployment

Docker will be used to package the application and its dependencies into a reproducible deployment environment.

## 11. Repository Structure

The repository will evolve as the project develops. Dataset files, trained weights, and generated outputs will be managed separately from source code.

## 12. License

The original source code of this project is licensed under the MIT License.

Third-party datasets, pretrained models, and external resources remain subject to their respective licenses and usage conditions.