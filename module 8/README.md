# Module 8 – Model Optimization, Deployment & Monitoring

## Overview

This repository contains the implementation of **Module 8**, focused on optimizing, deploying, monitoring, and explaining a machine learning image classification model.

The work was completed using five Google Colab notebooks, covering model optimization, ONNX export and benchmarking, API development, MLflow experiment tracking, drift detection, and Grad-CAM explainability.

The objective was to build an optimized and deployable machine learning pipeline while evaluating model performance before and after optimization.

## Module Objectives

- Optimize the Module 2 image classification model using quantization and pruning.
- Compare FP32 and INT8 model performance.
- Export the optimized model to ONNX format and benchmark inference performance.
- Develop a FastAPI-based serving architecture.
- Containerize the serving application using Docker.
- Track experiments and model versions using MLflow.
- Integrate the Module 7 RAG system into the serving architecture.
- Implement data drift detection using KS tests and Population Stability Index (PSI).
- Generate Grad-CAM visualizations for model explainability.

## Repository Structure

The implementation is organized into five Google Colab notebooks:

```text
Module-8/
│
├── Day_1_Model_Optimization.ipynb
├── Day_2_ONNX_Export_Benchmarking.ipynb
├── Day_3_FastAPI_Docker_Serving.ipynb
├── Day_4_MLflow_Experiment_Tracking.ipynb
├── Day_5_Drift_Detection_GradCAM.ipynb
│
└── README.md
```

## Module Implementation

### Day 1 – Model Optimization

Focused on optimizing the Module 2 image classification model.

- FP32 baseline model evaluation.
- INT8 quantization.
- Model pruning.
- Comparison of accuracy, model size, and inference latency.
- Per-class accuracy comparison between FP32 and INT8.

### Day 2 – ONNX Export and Benchmarking

Focused on model interoperability and inference performance.

- Exported the optimized model to ONNX format.
- Benchmarked ONNX inference performance.
- Compared inference performance against the original model.

### Day 3 – API Development and Containerization

Focused on building the model-serving layer.

- Developed a FastAPI-based inference API.
- Integrated the ONNX model for inference.
- Prepared Docker-based containerization.
- Incorporated the Module 7 RAG system into the API architecture.

### Day 4 – MLflow Experiment Tracking

Focused on experiment tracking and model management.

- Logged model experiments using MLflow.
- Tracked model parameters and evaluation metrics.
- Maintained experiment records and model versioning.

### Day 5 – Drift Detection and Explainability

Focused on monitoring model inputs and understanding model predictions.

**Drift Detection**
- Generated clean and deliberately corrupted input streams.
- Evaluated input quality metrics.
- Applied Kolmogorov-Smirnov (KS) tests.
- Calculated Population Stability Index (PSI).
- Evaluated drift detection thresholds and false-positive behavior.

**Grad-CAM Explainability**
- Generated Grad-CAM heatmaps.
- Visualized image regions influencing model predictions.
- Evaluated model attention through visual explanations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Google Colab | Notebook execution |
| TensorFlow / Keras | Model development and optimization |
| ONNX | Model export and inference |
| FastAPI | API development |
| Docker | Application containerization |
| MLflow | Experiment tracking and model management |
| NumPy & Pandas | Data processing and evaluation |
| Scikit-learn | Statistical evaluation and drift detection |
| Matplotlib | Visualizations and Grad-CAM |
| Module 7 RAG | Retrieval-Augmented Generation integration |

## Execution Instructions

1. Clone this repository:

   ```bash
   git clone <your-github-repository-url>
   ```

2. Open [Google Colab](https://colab.research.google.com/).

3. Upload the notebooks or open them directly from the GitHub repository.

4. Execute the notebooks in the following order:

   - Day 1 – Model Optimization
   - Day 2 – ONNX Export and Benchmarking
   - Day 3 – FastAPI and Docker Serving
   - Day 4 – MLflow Experiment Tracking
   - Day 5 – Drift Detection and Grad-CAM

5. Follow the instructions and dependencies specified within each notebook.

## Expected Deliverables

- Optimized image classification model.
- FP32 vs INT8 vs pruning performance comparison.
- ONNX-exported model and inference benchmarks.
- FastAPI-based model-serving implementation.
- Docker containerization configuration.
- MLflow experiment tracking and model versioning.
- Module 7 RAG integration.
- Clean vs shifted input stream drift detection results.
- Grad-CAM explainability visualizations.
- Before-and-after optimization report.

## Conclusion

Module 8 brings together model optimization, deployment, experiment tracking, data drift monitoring, and explainability into a unified machine learning workflow.

The five notebooks document the implementation and evaluation of each stage, demonstrating the progression from an initial image classification model to an optimized and deployable ML pipeline.

