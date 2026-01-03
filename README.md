Rice Leaf Disease Detection Using Deep Learning
📌 Overview

This project is a deep learning–based image classification system designed to detect and classify diseases in rice leaves. It helps farmers and agricultural experts identify plant diseases early, reducing crop loss and improving yield.

The model uses Convolutional Neural Networks (CNNs) and MobileNet architecture to classify rice leaf images into three categories:

Healthy

Brown Spot

Leaf Smut

🎯 Objective

To build an automated system that can accurately identify rice leaf diseases from images and support faster and more reliable crop health monitoring.

🗂 Dataset

Total images: 120

Classes: Healthy, Brown Spot, Leaf Smut

Images were resized, normalized, and augmented before training.

⚙️ Methodology

Data Preprocessing

Image resizing and normalization

Data augmentation

Train-test split

Exploratory Data Analysis (EDA)

Visualized class distribution

Checked image quality

Model Building

Implemented CNN models using TensorFlow and Keras

Used MobileNet for transfer learning

Model Evaluation

Evaluated using accuracy and loss metrics

📊 Results

Model Accuracy: 85%

Improved baseline performance by 15%

Successfully classified three rice leaf disease categories

🛠 Technologies Used

Python

TensorFlow & Keras

OpenCV

NumPy & Pandas

Matplotlib

🚀 How to Run

Clone the repository

git clone https://github.com/your-username/rice-leaf-disease-detection.git


Install required libraries

pip install -r requirements.txt


Run the notebook or script

jupyter notebook

📌 Conclusion

This project demonstrates how deep learning can be used in agriculture to automate disease detection, reduce manual effort, and improve decision-making. With larger datasets, the model can be deployed as a real-world crop disease monitoring system.