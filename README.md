# Neural Style Transfer using TensorFlow & VGG19

This repository contains my implementation of **Neural Style Transfer** from the **Deep Learning Specialization** (Course 4: Convolutional Neural Networks) by DeepLearning.AI on Coursera.

Neural Style Transfer is an algorithm that takes a **content image** and a **style image**, and generates a new image that combines the content of the first with the artistic style of the second.

### Example Result
Content Image (Louvre) + Style Image (Monet) → Generated Artistic Image

---

## What is Implemented

- Content Cost Function
- Style Cost Function (using Gram Matrix)
- Multi-layer Style Cost
- Total Cost Function
- Training step with Adam optimizer
- Full training pipeline using pre-trained **VGG19**

---

## Technologies Used

- Python
- TensorFlow 2.x
- Keras
- NumPy
- Matplotlib
- PIL (Pillow)

---

## How to Run

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install tensorflow numpy matplotlib pillow
