# ResNet18-CIFAR10-Image-Classifier

A complete deep learning project implementing an image classification system using a custom-built ResNet18 architecture trained on the CIFAR-10 dataset with PyTorch.

---

## Project Description

This project builds a convolutional neural network from scratch based on the ResNet18 architecture to classify images into 10 different categories from the CIFAR-10 dataset.

The main goal is to demonstrate:

* Building a deep neural network architecture manually
* Training a model on image data
* Evaluating performance using validation and test sets
* Visualizing learning curves
* Performing single-image predictions

---

## Dataset

* **Dataset:** CIFAR-10
* **Number of Classes:** 10
* **Image Size:** 32x32 RGB
* **Training Samples:** 50,000
* **Test Samples:** 10,000

### Classes

* plane
* car
* bird
* cat
* deer
* dog
* frog
* horse
* ship
* truck

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* Matplotlib
* PIL (Pillow)
* NumPy

---

## Key Features

* Custom implementation of ResNet18 architecture
* Data augmentation:

  * Random cropping
  * Horizontal flipping
* Training / Validation split
* GPU support
* Performance visualization
* Test evaluation
* Single image prediction

---

## How to Run

### 1. Clone the Repository

```
git clone <your-repository-link>
cd ResNet18-CIFAR10-Image-Classifier
```

### 2. Install Requirements

```
pip install -r requirements.txt
```

### 3. Run the Notebook

Open and run:

```
ResNet18_CIFAR10.ipynb
```

Run all cells sequentially to:

* Download dataset
* Train the model
* Evaluate performance
* Test predictions

---

## Model Training

* Optimizer: Adam
* Loss Function: CrossEntropyLoss
* Epochs: 20
* Batch Size: 64

---

## Results

The project includes:

* Training and validation accuracy curves
* Training and validation loss curves
* Final test accuracy evaluation

---

## Prediction Example

After training, the model can predict the class of a single image:

```python
predicted = predict_pil_image(image, model, device)
print("Predicted class:", predicted)
```

---

## Future Improvements

Possible extensions:

* Hyperparameter tuning
* Using learning rate scheduling
* Trying deeper networks
* Adding confusion matrix
* Transfer learning with pretrained models

---

## Author

[Your Name]

Data Science & Artificial Intelligence Student
Computer Vision and Deep Learning Enthusiast

---

## License

This project is for educational purposes.
