# Artificial Intelligence & Computer Vision Labs

Collection of academic AI and computer vision practices developed in Python, covering **image processing, OCR, facial recognition/classification and object detection with YOLO**.

This repository is maintained by **Náraly Monge Contreras** as part of her Data Science and Artificial Intelligence portfolio.

## Projects Included

### 1. Image Processing with OpenCV

**Python · OpenCV · NumPy · Matplotlib**

Image preprocessing pipeline that applies:

- Grayscale conversion
- Gaussian blur
- Canny edge detection
- Otsu thresholding
- Morphological operations
- Basic object/block detection
- Comparative visualization of processing stages

Notebook:

`notebooks/01_opencv_image_processing.ipynb`

> Note: the original practice loads its demonstration image from an external URL. A stock-watermarked image used during the class exercise is intentionally not redistributed in this repository.

---

### 2. OCR Document Extraction & Model Comparison

**Python · OpenCV · PyTesseract · EasyOCR · Gemini API · Regex**

Document-processing workflow that compares three text extraction approaches on an academic invoice:

- PyTesseract
- EasyOCR
- Gemini
- Image preprocessing with grayscale and Otsu thresholding
- Regular-expression extraction of financial fields
- Accuracy comparison
- Execution-time comparison
- DataFrame and chart-based evaluation

The Gemini API key is read securely from **Google Colab Secrets** and is not stored in the notebook.

Notebook:

`notebooks/02_ocr_document_extraction.ipynb`

Sample document:

`assets/invoice_sample.jpg`

---

### 3. Facial Recognition Model Comparison

**Python · TensorFlow · CNN · Scikit-learn · PCA · SVM · Pandas · Seaborn**

Machine-learning practice using the **LFW People** dataset to compare two supervised classification approaches:

- Convolutional Neural Network (CNN)
- SVM with PCA dimensionality reduction

The workflow includes:

- Dataset inspection
- Exploratory data analysis
- Class-distribution analysis
- Pixel statistics
- Null/infinite-value validation
- Duplicate-image removal
- Train/test split
- CNN training with early stopping
- PCA + SVM pipeline
- Classification reports
- Confusion matrices
- Accuracy and execution-time comparison

Notebook:

`notebooks/03_facial_recognition_models.ipynb`

> This notebook is an academic model-comparison exercise and is not intended for production biometric identification.

---

### 4. Intelligent Traffic Violation Detection

**Python · YOLOv8 · OpenCV · NumPy · Computer Vision**

Computer-vision system that detects vehicles and evaluates possible traffic violations using spatial rules.

The practice includes:

- Object detection with YOLO
- Vehicle bounding boxes
- Confidence filtering
- Vehicle-center calculation
- Pedestrian-crossing polygon definition
- Spatial analysis with `cv2.pointPolygonTest()`
- Traffic-light state simulation
- Rule-based infraction detection
- Visual output with detected vehicles and violation status

Notebook:

`notebooks/04_traffic_violation_detection_yolo.ipynb`

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Computer Vision | OpenCV, YOLOv8 |
| Machine Learning | Scikit-learn, SVM, PCA |
| Deep Learning | TensorFlow, CNN |
| OCR | PyTesseract, EasyOCR |
| Generative AI | Gemini API |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Google Colab / Jupyter |

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_opencv_image_processing.ipynb
│   ├── 02_ocr_document_extraction.ipynb
│   ├── 03_facial_recognition_models.ipynb
│   └── 04_traffic_violation_detection_yolo.ipynb
├── assets/
│   └── invoice_sample.jpg
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

Python packages used across the notebooks are listed in `requirements.txt`.

For the OCR notebook, **Tesseract OCR** must also be installed at system level when it is not already available.

## Academic Context

Academic practices developed as part of **Inteligencia Artificial I** at **Universidad Fidélitas**.

The repository groups complementary exercises into one portfolio project instead of publishing each class practice as a separate repository.

## Skills Demonstrated

- Image preprocessing
- Computer vision
- Object detection
- OCR
- Deep learning
- Supervised classification
- Dimensionality reduction
- Model evaluation
- Confusion matrices
- Data cleaning
- Exploratory data analysis
- API integration
- Rule-based decision logic
- Technical comparison of AI approaches

---

**Náraly Monge Contreras**  
Data Science | Software Development | Databases | Artificial Intelligence
