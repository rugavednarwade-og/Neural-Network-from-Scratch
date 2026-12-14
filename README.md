# Neural Network From Scratch – NumPy

## Description

This is a beginner-level Deep Learning project where I implemented the fundamental components of a neural network from scratch using Python and NumPy.

The project demonstrates how a basic neural network processes data through multiple layers, applies activation functions, and calculates prediction errors using a loss function.

For testing, I used the Spiral Dataset provided by NNFS (Neural Networks from Scratch), which contains data belonging to three different classes.

The main objective of this project is to understand the internal working of neural networks rather than relying on high-level deep learning frameworks.

## Features

- Implements dense (fully connected) neural network layers.
- Initializes weights using random values and biases using zeros.
- Implements the ReLU activation function.
- Implements the Softmax activation function.
- Implements Categorical Cross-Entropy loss.
- Supports categorical labels and one-hot encoded labels.
- Uses the Spiral Dataset for testing.
- Calculates and displays the network's prediction probabilities and loss.

## Technologies & Libraries Used

- **Python** – Main programming language.
- **NumPy** – Mathematical operations, matrix multiplication, and numerical computations.
- **NNFS** – Provides the Spiral Dataset and initializes consistent numerical behavior.

## Neural Network Architecture

The neural network consists of the following architecture:

```text
Input Layer (2 Neurons)
        |
        v
Dense Layer (3 Neurons)
        |
        v
ReLU Activation
        |
        v
Dense Layer (3 Neurons)
        |
        v
Softmax Activation
        |
        v
Output Probabilities
        |
        v
Categorical Cross-Entropy Loss
```

## Components Implemented

**1. Layer_Dense**

Creates a fully connected layer with randomly initialized weights and zero-initialized biases. It performs forward propagation using matrix multiplication.

**2. Activation_ReLU**

Implements the Rectified Linear Unit (ReLU) activation function, which converts negative values into zero while keeping positive values unchanged.

**3. Activation_Softmax**

Converts the network's raw output values into probabilities, where the probabilities across all classes sum to 1.

**4. Loss**

A
