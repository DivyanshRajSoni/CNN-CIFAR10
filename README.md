# CNN for CIFAR-10 Image Classification

A Convolutional Neural Network (CNN) built with **PyTorch** to classify images from the [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) dataset into 10 categories.

## Dataset

CIFAR-10 consists of 60,000 32×32 color images across 10 classes:

`airplane` `automobile` `bird` `cat` `deer` `dog` `frog` `horse` `ship` `truck`

- **Training set:** 50,000 images
- **Test set:** 10,000 images

## Model Architecture

| Layer | Details |
|-------|---------|
| Conv2d + ReLU | 3 → 32 filters, 3×3 kernel, padding=1 |
| MaxPool2d | 2×2, stride 2 |
| Conv2d + ReLU | 32 → 64 filters, 3×3 kernel, padding=1 |
| MaxPool2d | 2×2, stride 2 |
| Conv2d + ReLU | 64 → 128 filters, 3×3 kernel, padding=1 |
| MaxPool2d | 2×2, stride 2 |
| Flatten | 4×4×128 = 2048 |
| Linear + ReLU | 2048 → 256 |
| Linear | 256 → 10 |

## Training

- **Loss:** CrossEntropyLoss
- **Optimizer:** Adam
- **Batch Size:** 64
- **Epochs:** 10

## Requirements

- Python 3.x
- PyTorch
- torchvision

## Usage

Open and run `CNN_for_Cifar10.ipynb` in Jupyter Notebook or VS Code. The dataset will be downloaded automatically on first run.

## License

This project is open source and available under the [MIT License](LICENSE).
