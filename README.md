# Image-Classification-using-CNN
# 🖼️ Image Classification with Convolutional Neural Networks (CNN)

Standard neural networks struggle with images because they flatten spatial data. This repository implements a **Convolutional Neural Network (CNN)** using **TensorFlow and Keras** to classify the CIFAR-10 dataset, demonstrating how "filters" can automatically detect edges, shapes, and complex patterns in color images.

---

## 🛠️ The Deep Learning Stack
* **Framework:** TensorFlow & Keras
* **Dataset:** CIFAR-10 (60,000 $32 \times 32$ color images in 10 classes)
* **Libraries:** NumPy (Data manipulation), Matplotlib (Visualization)
* **Techniques:** Data Normalization, Convolution, Max Pooling, and Softmax Activation.

---

## 🧠 Why CNN instead of ANN?
In this project, I compared a standard ANN with a CNN to visualize the difference in performance:
* **ANN Limitations:** Flattens the image into a 1D vector ($32 \times 32 \times 3 = 3072$ inputs), losing the spatial relationship between pixels.
* **CNN Advantage:** Uses "kernels" to scan the image, preserving the 2D structure and reducing the number of trainable parameters, leading to higher accuracy and lower computational cost.

---

## 🏗️ Model Architecture

The CNN was built with a specialized feature-extraction front-end and a classification back-end:

1.  **Convolutional Layer (`Conv2D`):** Applies filters to the image to create "feature maps."
2.  **Pooling Layer (`MaxPooling2D`):** Downsamples the feature maps to reduce dimensionality and make the model "translation invariant."
3.  **Flattening:** Prepares the 2D maps for the final dense layers.
4.  **Dense Layers:** Fully connected layers that perform the final classification.
5.  **Softmax Activation:** Used in the final layer to output a probability distribution across the 10 classes.



---

## 🧪 Project Workflow

### 1. Data Visualization
* Implemented a `plot_sample` function to visualize the CIFAR-10 images with their respective labels (e.g., ship, frog, truck).

### 2. Normalization
* Scaled RGB values from $[0, 255]$ to $[0, 1]$ to improve gradient descent convergence speed.

### 3. Model Training & Evaluation
* **Optimizer:** Used the **Adam** optimizer for adaptive learning rates.
* **Loss Function:** `sparse_categorical_crossentropy`.
* **Accuracy:** Observed a significant jump in performance when moving from the baseline ANN to the CNN architecture.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)

2. **Install Dependencies:**
      pip install tensorflow numpy matplotlib
   
3. **Execute:**
      Open CNN.ipynb in Jupyter or VS Code to see the sample images and the model performance comparison.
