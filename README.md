This project implements a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify images from the Fashion MNIST dataset. The model learns to recognize different categories of clothing and accessories from grayscale images and demonstrates the complete deep learning workflow, including data preprocessing, model training, evaluation, visualization.



This project was developed to gain hands-on experience with computer vision and deep learning concepts such as convolutional layers, pooling layers, dropout, and neural network optimization.



The Fashion MNIST dataset is a collection of grayscale images of clothing items provided by Zalando Research. It serves as a more challenging alternative to the classic MNIST handwritten digit dataset.



Training Images: 60,000

Testing Images: 10,000

Image Size: 28 × 28 pixels

Color Channels: 1 (Grayscale)

Number of Classes: 10







Technologies Used:



Python

TensorFlow / Keras

NumPy

Matplotlib





CNN Architecture:



Input (28 × 28 × 1)

&#x20;       │

&#x20;       ▼

Conv2D (32 filters, 3×3, ReLU)

&#x20;       │

&#x20;       ▼

MaxPooling2D (2×2)

&#x20;       │

&#x20;       ▼

Conv2D (64 filters, 3×3, ReLU)

&#x20;       │

&#x20;       ▼

MaxPooling2D (2×2)

&#x20;       │

&#x20;       ▼

Flatten

&#x20;       │

&#x20;       ▼

Dense (128, ReLU)

&#x20;       │

&#x20;       ▼

Dropout (0.5)

&#x20;       │

&#x20;       ▼

Dense (10, Softmax)





**\*\*\*Test accuracy archieved-> 0.906799972**

