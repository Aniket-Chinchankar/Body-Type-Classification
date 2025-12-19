Here is the complete project documentation in Markdown format (README.md).

Body Type Classification using Deep Learning
This project implements a high-performance deep learning model to classify human body types into 50 distinct categories. Leveraging transfer learning with the MobileNetV2 architecture, the project includes data augmentation, model training, evaluation, and a real-time prediction interface.

🚀 Features
Transfer Learning: Utilizes pre-trained MobileNetV2 (ImageNet weights) for efficient feature extraction.

Data Augmentation: Enhances model robustness using ImageDataGenerator with rotation, shifting, and horizontal flipping.

Performance Visualization: Automatic plotting of training/validation accuracy and loss.

Comprehensive Evaluation: Generates detailed classification reports and confusion matrices for all 50 classes.

Real-Time Detection: Logic included for live body type classification via webcam using OpenCV.

🛠️ Prerequisites
Ensure you have Python 3.10+ installed. You will need the following libraries:

TensorFlow 2.x

NumPy

Matplotlib

OpenCV (opencv-python)

Scikit-learn

Seaborn

Installation
Install all dependencies using pip:

Bash

pip install tensorflow numpy matplotlib opencv-python scikit-learn seaborn
📂 Dataset Structure
The notebook is configured to look for a dataset at somaset/somaset. The data should be organized into subfolders named after their respective classes:

Plaintext

somaset/
└── somaset/
    ├── 01/  (Images for class 1)
    ├── 02/  (Images for class 2)
    └── ...
    └── 50/  (Images for class 50)
Current configuration supports 80,000 training images and 20,000 validation images across 50 classes.

🧠 Model Configuration
Base Model: MobileNetV2 (non-trainable base).

Input Size: 224x224x3 pixels.

Classifier: Global Average Pooling -> Dropout (20%) -> Dense Softmax Layer.

Optimizer: Adam (learning rate = 0.0001).

🚀 How to Run
Method 1: Jupyter Notebook (Standard)
Launch: Open the main.ipynb file in Jupyter Lab or VS Code.

Setup: Run the first cell to install/verify dependencies.

Train: Execute the "Data Preparation" and "Build the Model" cells.

Execute: Run the training cell (model.fit). The model is set to run for 10 epochs.

Save: The model will be exported as body_type_model.h5.

Method 2: Real-Time Webcam Detection
The notebook contains an OpenCV-based real-time detection block.

Ensure your webcam is connected.

Load your trained model (body_type_model.h5).

Run the Webcam Logic cell.

A window will appear showing the live feed with a label and confidence score (e.g., "01 (C1): 85.0%").

Exit: Press the 'q' key to stop the camera.

🧪 Testing Specific Images
You can test the model on local images using the predict_body_type function:

Python

prediction, confidence = predict_body_type('path/to/your/image.jpg')
print(f"Detected Type: {prediction} | Confidence: {confidence*100:.1f}%")
📊 Results
Upon completion, the notebook generates:

Accuracy/Loss Curves: Visualizing training progress.

Classification Report: Precision, Recall, and F1-score for every body type.