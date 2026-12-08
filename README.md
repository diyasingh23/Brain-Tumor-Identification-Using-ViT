# Brain Tumor Identification Using Vision Transformers (ViT)

## 1. Project Overview

Brain Tumor Identification Using Vision Transformers (ViT) is an AI-based healthcare project that aims to detect the presence of brain tumors from MRI images using Deep Learning.

The project uses a pre-trained Vision Transformer (ViT) model to classify brain MRI scans into two categories:

- **Tumor:** MRI images showing the presence of a brain tumor.
- **No Tumor:** MRI images showing no tumor.

The objective is to explore how Transformer-based deep learning architectures can support automated medical image classification.

## 2. Dataset

This project uses the **BRISC 2025 Brain MRI Dataset**.

The original dataset contains four categories:
- Glioma
- Meningioma
- Pituitary
- No Tumor

For this project, the classification task was converted into a binary classification problem (Tumor vs No Tumor).

**Dataset details:**
- Original training images: 5,000
- Training images after duplicate removal: 4,955
- Testing images: 1,000

## 3. Technology Stack

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- Vision Transformer (ViT)
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## 4. Model Architecture

The project uses the pre-trained **Vision Transformer (ViT)** model:

`google/vit-base-patch16-224-in21k`

The model processes MRI images by dividing them into patches and learning relationships between these patches using Transformer attention mechanisms.

**Model configuration:**
- Image resolution: 224 × 224
- Optimizer: AdamW
- Learning rate: 2e-5
- Training epochs: 5
- Class weights: Applied to address class imbalance.

## 5. Methodology

The project follows these major steps:

1. Dataset loading and exploration.
2. Data cleaning and duplicate removal.
3. Conversion of four-class classification into binary classification.
4. MRI image preprocessing and resizing.
5. Loading the pre-trained Vision Transformer model.
6. Model fine-tuning using the training dataset.
7. Model evaluation on the test dataset.
8. Performance analysis using classification metrics and a confusion matrix.

## 6. Results and Performance

The Vision Transformer model achieved the following results on the test dataset:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 99.60% |
| Precision | 100% |
| Recall | 99.53% |
| F1-Score | 99.77% |

These results demonstrate strong classification performance on the evaluated dataset.

## 7. Project Implementation

The project was implemented using Google Colab.

The Jupyter Notebook (`.ipynb`) contains the complete implementation, including:
- Data preprocessing
- Model loading and configuration
- Model training
- Evaluation
- Performance analysis

## 8. Future Scope

- Extend the model to classify different types of brain tumors.
- Explore larger and more diverse MRI datasets.
- Develop an interactive web application for MRI image classification.
- Investigate explainable AI techniques to improve model interpretability.

## 9. Disclaimer

This project is developed for academic and educational purposes only. It is not intended to replace professional medical diagnosis or clinical decision-making.

## 10. Author

**B.Tech – Computer Science and Engineering (AI Specialization)**

**Project:** AI in Healthcare – Brain Tumor Identification Using Vision Transformers (ViT)
