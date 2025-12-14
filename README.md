 Cat vs Dog Image Classification using SVM

 Project Overview

This project implements a **Cat vs Dog image classification system** using a **Support Vector Machine (SVM)** algorithm. Instead of deep learning, the model uses **handcrafted feature extraction (HOG – Histogram of Oriented Gradients)**, making it lightweight, interpretable, and suitable for academic and beginner machine learning projects.

The dataset is provided in **ZIP format**, which is automatically extracted and processed by the code.

 Objectives

* To classify images into **Cat** or **Dog** categories
* To understand image preprocessing and feature extraction
* To apply **SVM** for binary image classification
* To evaluate model performance using standard ML metrics

 Algorithm Used

* **Support Vector Machine (SVM)**

  * Kernel: Radial Basis Function (RBF)
  * Works by finding an optimal hyperplane that separates cat and dog feature vectors
 Dataset Description

* Dataset consists of two classes:

  * `cats`
  * `dogs`
* Images are stored inside a **ZIP file**
* After extraction, images are organized into class-specific folders

### Dataset Structure (After Extraction)

```
extracted_data/
└── dataset/
    ├── cats/
    │   ├── cat1.jpg
    │   ├── cat2.jpg
    │   └── ...
    ├── dogs/
        ├── dog1.jpg
        ├── dog2.jpg


 Methodology

 1. ZIP Extraction

* The dataset ZIP file is extracted programmatically using Python
* Ensures automation and reproducibility

 2. Image Preprocessing

* Convert images to grayscale
* Resize images to a fixed size (128×128)
* Remove variations due to image size and color

 3. Feature Extraction (HOG)

* Extracts edge, shape, and texture information
* Reduces dimensionality while preserving important visual features

 4. Feature Scaling

* Standardization using `StandardScaler`
* Ensures equal contribution of all features

5. Model Training

* SVM model trained using extracted HOG features
* RBF kernel used for non-linear separation

 6. Model Evaluation

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix



 Results

* Achieves **realistic accuracy (70%–85%)** depending on dataset size and quality
* Demonstrates effectiveness of traditional ML techniques for image classification

 Advantages

* Lightweight and fast
* No GPU required
* Easy to understand and explain
* Suitable for small to medium datasets
* Ideal for academic projects and ML fundamentals

 Limitations

* Performance lower than deep learning models on large datasets
* Requires manual feature extraction
* Sensitive to image quality and noise
 Applications

* Pet image classification systems
* Computer vision learning projects
* Academic demonstrations of SVM
* Image classification without deep learning

 Technologies Used

* Python
* OpenCV
* Scikit-learn
* Scikit-image
* NumPy

---

## ▶️ How to Run the Project

1. Place the dataset ZIP file in the project directory
2. Install required libraries

  bash
   pip install opencv-python scikit-image scikit-learn numpy
   
3. Run the Python script
4. View accuracy and classification metrics in the console

 Conclusion

This project successfully demonstrates how **Support Vector Machines combined with HOG features** can be used for effective image classification. It provides a strong fo
