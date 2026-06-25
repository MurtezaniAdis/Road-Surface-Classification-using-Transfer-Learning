# Road Surface Classification using Transfer Learning

This project focuses on classifying road surface conditions using deep learning and transfer learning techniques. The goal is to distinguish between different road surface types (e.g., asphalt, gravel, wet road, damaged road) based on image data.

---

## Project Overview

Road surface classification is an important task in autonomous driving and intelligent transportation systems. This project applies **Convolutional Neural Networks (CNNs)** with **transfer learning** to improve classification performance while reducing training time and data requirements.

---

## Approach

The project uses a transfer learning pipeline:

* Pretrained CNN models (e.g., ResNet-18 / InceptionV3)
* Fine-tuning on a custom road surface dataset
* Image preprocessing and augmentation
* Training and evaluation using accuracy and loss metrics

---

## Dataset

The dataset is **not included in this repository** due to size constraints.

You can download the dataset from kaggle or from the direct homepage: https://www.kaggle.com/datasets/cristvollerei/rscd-dataset-1million/data


### Setup:

1. Download the dataset
2. Place it in the `data/` directory
3. Ensure the following structure:

   ```
   data/train/class_name/
   data/val/class_name/
   data/test/class_name/
   ```
4. Depending on your structure you will have to change the paths inside the notebook.
5. To make it easier use google colab and google drive

---

## Requirements

Install dependencies:

```bash
pip install tensorflow keras numpy matplotlib scikit-learn
```

If using Jupyter:

```bash
pip install notebook
```

---

## How to Run

1. On google colab: open notebook with colaborator
2. pick the free T4 GPU
3. Run program

---

## Results

The model is evaluated using:

* Accuracy
* Loss curves
* Confusion matrix
* Sample predictions

---

## Techniques Used

* Transfer Learning
* Data Augmentation
* CNN Feature Extraction
* Fine-Tuning Pretrained Models

---

## 👤 Author

*Melih Güldogdu
*Mohammadi Maisam
*Murtezani Adis
Computer Science Students

---

## 📜 License

This project is intended for educational purposes.
