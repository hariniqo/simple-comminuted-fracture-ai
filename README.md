# 🦴 Simple vs Comminuted Fracture Classification Using CNN

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Deep%20Learning-CNN-success" />
  <img src="https://img.shields.io/badge/Computer%20Vision-X--Ray-blueviolet" />
  <img src="https://img.shields.io/badge/Platform-Kaggle-20BEFF?logo=kaggle&logoColor=white" />
</p>

<p align="center">
  <b>An AI-powered medical image classification project using Convolutional Neural Networks (CNN) to distinguish Simple and Comminuted Bone Fractures from X-ray images.</b>
</p>

---

## 📌 About the Project

Bone fractures are common injuries that require accurate examination and classification. This project explores the application of **Deep Learning and Computer Vision** to classify bone fracture X-ray images using a Convolutional Neural Network (CNN).

The model is trained using original and augmented X-ray images to investigate fracture classification across different dataset variations.

The project uses TensorFlow and Keras to build, train, evaluate, and save a CNN-based image classification model.

## 🎯 Project Objectives

- Develop a CNN-based bone fracture classification model.
- Identify Simple and Comminuted fracture image categories.
- Work with original and augmented X-ray datasets.
- Preprocess and standardize X-ray images.
- Train a deep learning model using TensorFlow/Keras.
- Perform predictions on unseen X-ray images.

## 🧠 Dataset Structure

The project uses the **Simple vs Comminuted Fractures X-ray Dataset** from Kaggle.

Dataset Source: [Orvile – Simple vs Comminuted Fractures X-ray Data](https://www.kaggle.com/datasets/orvile/simple-vs-comminuted-fractures-x-ray-data)

The dataset is organized into four folders:

```text
Fracture_Dataset/
│
├── Aug_Simple/
│   └── Augmented Simple Fracture Images
│
├── Aug_Comminuted/
│   └── Augmented Comminuted Fracture Images
│
├── Ori_Simple/
│   └── Original Simple Fracture Images
│
└── Ori_Comminuted/
    └── Original Comminuted Fracture Images
```

### Dataset Categories

| Category | Description |
|---|---|
| Aug_Simple | Augmented simple fracture X-rays |
| Aug_Comminuted | Augmented comminuted fracture X-rays |
| Ori_Simple | Original simple fracture X-rays |
| Ori_Comminuted | Original comminuted fracture X-rays |

**Note:** These are four dataset folders, not four independent clinical fracture types. The folders combine fracture type with image origin (original or augmented).

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| NumPy | Numerical operations |
| Matplotlib | Image visualization |
| Kaggle | Dataset and notebook environment |

## 🏗️ Model Architecture

The project implements a Sequential CNN architecture.

```text
             Input X-ray Image
               (224 × 224)
                    │
                    ▼
             Convolution Layer
                  (32)
                    │
                    ▼
              Max Pooling
                    │
                    ▼
             Convolution Layer
                  (64)
                    │
                    ▼
              Max Pooling
                    │
                    ▼
             Convolution Layer
                  (128)
                    │
                    ▼
              Max Pooling
                    │
                    ▼
                Flatten
                    │
                    ▼
             Dense Layer (128)
                    │
                    ▼
             Softmax Layer (4)
                    │
                    ▼
             Classification
```

### Model Configuration

| Parameter | Value |
|---|---|
| Architecture | Sequential CNN |
| Input Image Size | 224 × 224 |
| Batch Size | 32 |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |
| Evaluation Metric | Accuracy |
| Epochs | 10 |
| Activation | ReLU |
| Output Activation | Softmax |
| Validation Split | 20% |

## 🔄 Project Workflow

1. **Dataset Collection** – Obtain the fracture X-ray dataset from Kaggle.
2. **Dataset Organization** – Separate original and augmented images into four folders.
3. **Image Preprocessing** – Resize images to 224 × 224 and normalize pixel values.
4. **Data Splitting** – Divide the dataset into training and validation subsets.
5. **CNN Development** – Build a Sequential CNN with convolutional and pooling layers.
6. **Model Training** – Train the model using the Adam optimizer.
7. **Model Saving** – Export the trained model in HDF5 format.
8. **Prediction** – Load an X-ray image and predict its dataset category.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/hariniqo/simple-comminuted-fracture-ai.git
```

### 2. Navigate to the Project

```bash
cd simple-comminuted-fracture-ai
```

### 3. Install Dependencies

```bash
pip install tensorflow numpy matplotlib kagglehub
```

### 4. Download the Dataset

Download the dataset from Kaggle:

https://www.kaggle.com/datasets/orvile/simple-vs-comminuted-fractures-x-ray-data

### 5. Run the Notebook

Open the notebook:

`simple_comminuted_fracture_ai.ipynb`

You can execute it using:
- Google Colab
- Kaggle Notebooks
- Jupyter Notebook

Run the notebook cells sequentially to preprocess the dataset, train the CNN model, and perform predictions.

## 💾 Model Output

The trained model is saved as:

```text
Simple_vs_Comminuted_Fracture.h5
```

The saved model can be loaded for subsequent image classification experiments.

## 🔬 Future Enhancements

- Implement advanced CNN architectures such as ResNet50 and DenseNet121.
- Introduce explainable AI techniques such as Grad-CAM.
- Improve model generalization through robust data augmentation.
- Evaluate precision, recall, F1-score, and confusion matrix.
- Develop a web-based interface for X-ray image prediction.
- Extend classification to fracture shape, displacement, and fragment count.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis, radiologist interpretation, or clinical decision-making.

Model predictions should not be used as the sole basis for medical treatment.

## 👩‍💻 Author

**Harini R**

Artificial Intelligence and Data Science Student

- GitHub: [@hariniqo](https://github.com/hariniqo)
- Project Repository: [Simple Comminuted Fracture AI](https://github.com/hariniqo/simple-comminuted-fracture-ai)

---

<p align="center">
  <b>Building Intelligent Solutions Through Artificial Intelligence 🧠</b>
  <br/>
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
