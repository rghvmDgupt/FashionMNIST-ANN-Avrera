# Fashion-MNIST Clothing Classification

## Objective

This project implements a clothing classification system using the Fashion-MNIST dataset.

The project contains:

1. Artificial Neural Network implemented from scratch using NumPy.
2. Equivalent implementation using PyTorch.

## Dataset

Fashion-MNIST consists of 70,000 grayscale images of clothing items belonging to 10 classes.

Classes:

* T-shirt/top
* Trouser
* Pullover
* Dress
* Coat
* Sandal
* Shirt
* Sneaker
* Bag
* Ankle Boot

## ANN Architecture

Input Layer: 784 neurons

Hidden Layer 1: 128 neurons (ReLU)

Hidden Layer 2: 64 neurons (ReLU)

Output Layer: 10 neurons (Softmax)

## Results

### NumPy ANN

* Implemented forward propagation
* Implemented backpropagation
* Implemented gradient descent

### PyTorch ANN

* Optimizer: Adam
* Loss Function: CrossEntropyLoss
* Test Accuracy: 88%

## Visualizations

* Loss Curve
* Confusion Matrix
* Prediction Examples

## Author

Raghavam Gupta
IIT (BHU) Varanasi
