[README_Food.md](https://github.com/user-attachments/files/36705676/README_Food.md)
# Foof-classifier-CNN-project-
This project is trained on Ten classes 
# Fast Food Image Classification

## Project Overview

This project builds a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify fast-food images into one of 10 image categories. The notebook loads the training and validation image folders, checks image files for corruption, applies data augmentation, trains a CNN, and saves the best model checkpoint.

## Dataset

The notebook uses the **Fast Food Classification V2** dataset.

The dataset is expected to be extracted into the following Google Colab directory:

```text
/content/Fast Food Classification V2/
├── Train/
│   ├── class_1/
│   ├── class_2/
│   └── ...
└── Valid/
    ├── class_1/
    ├── class_2/
    └── ...
```

Dataset information recorded in the notebook:

- Training images: **15,000**
- Validation images: **3,500**
- Number of classes: **10**
- Image size: **224 × 224**
- Batch size: **32**

The exact category names are read automatically from the dataset directory structure by Keras.

## Technologies and Libraries

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Pillow (PIL)

## Installation

Install the required packages:

```bash
pip install tensorflow numpy matplotlib seaborn pillow
```

## Project Workflow

1. **Import libraries** – Imports TensorFlow/Keras and the libraries used for numerical operations and visualization. Random seeds are set to `42`.
2. **Extract the dataset** – Extracts the ZIP archive from the Google Drive path specified in the notebook.
3. **Load images** – Loads images from the `Train` and `Valid` folders using `image_dataset_from_directory()`.
4. **Check image files** – Opens each image with Pillow and removes files that cannot be verified as valid images.
5. **Visualize samples** – Displays sample images with their corresponding class labels.
6. **Apply data augmentation** – Uses random horizontal flipping, rotation, zoom, contrast, and saturation to vary training images.
7. **Detect input dimensions and class count** – Reads the image dimensions from the training dataset and determines the number of classes automatically.
8. **Build the CNN** – Creates convolutional, batch-normalization, max-pooling, dropout, and dense layers. The final softmax layer produces predictions for the 10 classes.
9. **Compile the model** – Uses the Adam optimizer with a learning rate of `0.001`, sparse categorical cross-entropy loss, and accuracy as the metric.
10. **Train the model** – Trains for up to 40 epochs using the training and validation datasets.
11. **Use training callbacks** – Early stopping, model checkpointing, and learning-rate reduction are configured to support training and retain the best validation-accuracy checkpoint.

## Model Architecture

The CNN includes:

- Input layer using the detected image dimensions
- Data augmentation
- Rescaling of pixel values to the `0–1` range
- Convolutional blocks with 32, 64, 128, and 256 filters
- Batch normalization and max pooling
- Dropout for regularization
- Global average pooling
- Dense layer with 256 units
- Softmax output layer for 10 classes

## Training Configuration

| Setting | Value |
|---|---|
| Image size | 224 × 224 |
| Batch size | 32 |
| Maximum epochs | 40 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss | Sparse categorical cross-entropy |
| Main metric | Accuracy |

## Model Checkpoint

The notebook configures the best model checkpoint to be saved at:

```text
/content/drive/MyDrive/CNN/best_food_modelv2.keras
```

The checkpoint monitors validation accuracy and saves only when a better validation-accuracy result is obtained.

## Training Result

The recorded training output shows a training accuracy of approximately **73.78%** at epoch 40 and a validation accuracy of approximately **58.17%** at that epoch. These are the values shown for the final recorded epoch, not a separate test-set evaluation.

## How to Run

1. Open the notebook in Google Colab or a compatible Jupyter environment.
2. Install the required libraries.
3. Place the dataset ZIP file in the Google Drive location used in the notebook.
4. Make sure the extracted dataset contains `Train` and `Valid` folders, each organized into class-specific subfolders.
5. Update the paths in the notebook if your folders are stored elsewhere.
6. Run the notebook cells in order.

## Notes

- The notebook uses Google Colab paths. These paths must be changed when running locally or in another environment.
- The training and validation folders must use matching class-folder names.
- The notebook does not show a separate test-set evaluation or a classification report.

## Author

Add your name here.
