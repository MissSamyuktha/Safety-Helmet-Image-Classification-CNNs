# Safety Helmet Image Classification with CNNs

## Introduction

This repository provides a deep learning solution for image classification focused on detecting safety helmets using Convolutional Neural Networks (CNNs). The project aims to automate the process of identifying whether a person is wearing a safety helmet in images, which is crucial for workplace safety monitoring and compliance. The approach leverages modern CNN architectures to achieve high accuracy in helmet detection from diverse image datasets.

## Features

- Automatic classification of images as "Helmet" or "No Helmet".
- Modular and extensible CNN-based architecture.
- End-to-end workflow, including data preprocessing, model training, evaluation, and prediction.
- Support for image augmentation to improve generalization.
- Easy visualization of training progress and results.
- Configurable hyperparameters for experimentation and tuning.

## Requirements

To run this project, ensure you have the following dependencies installed:

- Python 3.6 or higher
- TensorFlow (2.x recommended)
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Pillow (PIL)
- OpenCV (optional, for additional image processing)
- Jupyter Notebook (optional, for running notebooks interactively)

You can install core dependencies using pip:

```bash
pip install tensorflow keras numpy matplotlib scikit-learn pillow
```

## Usage

Follow these steps to use the Safety Helmet Image Classification project:

### 1. Clone the Repository

```bash
git clone https://github.com/MissSamyuktha/Safety-Helmet-Image-Classification-CNNs.git
cd Safety-Helmet-Image-Classification-CNNs
```

### 2. Prepare the Dataset

- Organize your dataset into `train` and `test` folders, with subfolders for each class (`Helmet`, `No Helmet`).
- Example structure:
  ```
  dataset/
    train/
      Helmet/
      No Helmet/
    test/
      Helmet/
      No Helmet/
  ```

### 3. Configure Hyperparameters

- Edit the main script or notebook to set key parameters like batch size, epochs, learning rate, and image dimensions.

### 4. Train the Model

- Run the training script or notebook:

```bash
python train.py
```
or open the provided Jupyter notebook and execute the cells step-by-step.

### 5. Evaluate the Model

- Assess performance using test data.
- Visualize accuracy and loss curves to monitor training.

### 6. Make Predictions

- Use the trained model to classify new images with a prediction script:

```bash
python predict.py --image path_to_image.jpg
```

### 7. Visualize Results

- Use built-in utilities to display prediction results and confusion matrices.

### Example Workflow Diagram

```mermaid
flowchart TD
    A[Start] --> B[Load Dataset]
    B --> C[Preprocess Images]
    C --> D[Augment Images]
    D --> E[Build CNN Model]
    E --> F[Train Model]
    F --> G[Validate Model]
    G --> H[Evaluate on Test Data]
    H --> I[Make Predictions]
    I --> J[Visualize Results]
    J --> K[End]
```

## Best Fit Model
**Model 4: VGG16 with Data Augmentation and Feed Forward Neural Network** is highly robust and generalizes well, thanks to:
- Transfer learning from VGG16
- Regularization via FFNN + Dropout
-Enhanced diversity through data augmentation
- Training & Validation Metrics: Perfect scores across Accuracy, Recall, Precision, and F1 reflects flawless classification on both sets.
- Epoch Progression: Rapid improvement from 71% to 100% accuracy by Epoch 2, with loss dropping to near-zero levels.  
Therefore, It is our strongest candidate for deployment-accurate, stable, and resilient to real-world variability.


## Actionble Recommendations  
- **Deploy Model 4 (VGG16 + FFNN + Data Augmentation)**  
  Achieved perfect test metrics, highly reliable for real-world use.
- **Integrate with CCTV or drone feeds**  
  Enables scalable, automated helmet compliance monitoring across large sites.
- **Implement real-time alert system**  
  Flags non-compliance instantly to supervisors, enhancing safety enforcement.
- **Develop a compliance dashboard**  
  Tracks helmet usage trends by location, shift, or team for data-driven oversight.
- **Establish a model maintenance loop**  
  Collect misclassified or edge-case images to retrain and improve model robustness.
- **Extend to detect other PPE (e.g., gloves, vests)**  
  Supports broader safety initiatives and regulatory compliance.
- **Optimize for edge deployment**  
  Use lightweight versions for on-site inference (e.g., Jetson Nano, Raspberry Pi).
- **Ensure ethical deployment**  
  Include privacy safeguards and worker consent protocols for responsible AI use.

---

## Final Insight
Model 4 is production-ready—accurate, scalable, and resilient. It aligns perfectly with SafeGuard Corp’s mission to automate safety enforcement and minimize human error.


Author: Samyuktha Kalivemula  
Linkedin: https://www.linkedin.com/in/samyuktha-kalivemula/


---
