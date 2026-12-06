# Intel Image Classification Using CNN

## Project Overview
This project focuses on classifying natural scene images using a Convolutional Neural Network (CNN) built from scratch using TensorFlow and Keras.

The model classifies images into six different categories: buildings, forest, glacier, mountain, sea and street.

## Dataset
**Dataset:** Intel Image Classification  
**Source:** [Kaggle – Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

The dataset contains images belonging to six classes:

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

The dataset is divided into training, testing and prediction folders.

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Dataset Loading
The dataset was downloaded using KaggleHub and loaded into Google Colab.

### 2. Data Preprocessing
The following preprocessing techniques were applied:

- Image resizing to 150 × 150 pixels.
- Normalisation using rescaling (1./255).
- Splitting the training dataset into 80% training and 20% validation data.
- Data augmentation using rotation, horizontal flipping, zooming and shifting.

### 3. CNN Model Development
A CNN model was developed from scratch using TensorFlow/Keras.

The architecture includes:

- Three convolutional layers with ReLU activation.
- Max pooling layers.
- Flatten layer.
- Fully connected Dense layer.
- Dropout regularisation to reduce overfitting.
- Softmax output layer for six-class classification.

### 4. Model Compilation
The model was compiled using:

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Evaluation Metric: Accuracy

### 5. Model Training and Validation
The CNN model was trained using the training dataset and validated using the validation dataset.

Early Stopping and Model Checkpointing were used to monitor validation loss, reduce unnecessary training and save the best-performing model.

### 6. Performance Visualisation
The following graphs were generated:

- Training vs Validation Accuracy
- Training vs Validation Loss

### 7. Model Evaluation
The trained model was evaluated using the test dataset.

The following performance metrics were calculated:

- Accuracy
- Precision
- Recall
- F1-score for each class
- Confusion Matrix

### 8. Prediction Visualisation
Ten random images from the test dataset were displayed with their actual labels and predicted labels to visually assess the model's classification performance.

## Model Architecture

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 64 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Conv2D | 128 filters, 3×3, ReLU |
| MaxPooling2D | 2×2 |
| Flatten | Feature flattening |
| Dense | 128 neurons, ReLU |
| Dropout | 0.5 |
| Output Dense | 6 neurons, Softmax |


## Conclusion

This project demonstrates the application of Convolutional Neural Networks for multi-class image classification. The model learns visual features from natural scene images and predicts their corresponding categories.

The use of data augmentation and dropout regularisation helps improve generalisation, while performance metrics and visualisations provide insights into the model's classification ability.

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Install the required libraries.
3. Download the dataset using KaggleHub.
4. Execute the preprocessing and data augmentation steps.
5. Build and compile the CNN model.
6. Train and validate the model.
7. Evaluate the model on the test dataset.
8. Visualise the predictions and performance metrics.

## Author
**Hari Nandhana S J**

GitHub: [Add your GitHub profile link](https://github.com/)
