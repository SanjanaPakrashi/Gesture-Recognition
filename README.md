Vision Transformer for Hand Gesture Classification
🧠 Overview

This project implements a Vision Transformer (ViT) from scratch in PyTorch to classify hand gestures — Thumbs Up, Thumbs Down, and Peace ✌️.
It demonstrates how self-attention can effectively replace convolutional layers for visual tasks, capturing both local and global image features.

⚙️ Setup Instructions
1. Open in Google Colab
open the notebook:
👉 https://colab.research.google.com/drive/1oi7fqa3OFG6hpGeLqey-6uBQtPE-i_3w?usp=sharing

2. Install dependencies

If running locally, install the required libraries:

pip install torch torchvision scikit-learn matplotlib pillow


If using Colab, these packages are preinstalled.

3. Dataset Setup

The dataset consists of three gesture categories:

Thumbs Up

Thumbs Down

Peace

Each folder should contain several RGB images of the gesture.
Example directory structure:

dataset/
│
├── ThumbsUp/
│   ├── img1.jpg
│   ├── img2.jpg
│   └── ...
│
├── ThumbsDown/
│   ├── img1.jpg
│   └── ...
│
└── Peace/
    ├── img1.jpg
    └── ...

📂 Dataset Link

If you used your own captured dataset, upload it to your Google Drive and link it in Colab as:

from google.colab import drive
drive.mount('/content/gdrive')
dataset_dir = '/content/gdrive/MyDrive/dataset'


Alternatively, you can use any similar hand gesture dataset, such as:
👉 Kaggle - Hand Gesture Recognition Dataset

4. Training the Model

To train the Vision Transformer:

python train_vit.py


or simply run all cells in the notebook Gesture_up,down,pc.ipynb.

Training logs show:

Epoch 1/10 - Loss: 1.0471, Accuracy: 0.4911
...
Epoch 10/10 - Loss: 0.1373, Accuracy: 0.9511


Model weights will be saved as:

vit_gesture.pth

5. Testing / Inference

To test with a webcam or uploaded image:

# Webcam inference
python realtime_infer.py

# or upload test images in Colab
from google.colab import files
uploaded = files.upload()


Predictions will display the gesture name and confidence score:

Image: peace.jpg — Predicted: Peace (Confidence: 0.95)

6. Visualizing Attention Maps

You can upload an image to visualize where the ViT model focuses:

uploaded = files.upload()
# visualize attention heatmap


This shows the self-attention map overlayed on the gesture, highlighting the hand region and key features used for classification.

📊 Results Summary
Metric	Value
Dataset	Custom 3-class gesture dataset
Input Size	64×64 pixels
Patch Size	16
Embedding Dim	128
Attention Heads	5
Epochs	12
Final Accuracy	95.1%
🧩 File Structure
│── Gesture_up,down,pc.ipynb       # Main notebook (training + testing)
│── vit_gesture.pth                # Saved model weights
│── train_vit.py                   # Optional script for training
│── README.md                      # Project documentation
│── /dataset                       # Dataset folder (3 gesture classes)

✍️ Author & Acknowledgements

Developed by: Sanjana Pakrashi (Roll No. 22051882)
Course: Machine Learning Lab – Vision Transformer Experiment
References:

Vaswani et al., “Attention Is All You Need”, 2017

Dosovitskiy et al., “An Image Is Worth 16×16 Words”, 2020