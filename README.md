# 🐶 Pet Image Classifier (AI Programming with Python)

A deep learning project that classifies pet images using pre-trained
Convolutional Neural Networks (CNNs) such as **AlexNet**, **VGG**, and
**ResNet**.

This project compares different CNN architectures to determine: -
Whether an image is of a dog - The correct dog breed (if applicable) -
Overall model performance statistics

------------------------------------------------------------------------

## 📌 Project Overview

This application uses transfer learning with pretrained ImageNet models
to classify pet images.

The program: - Loads pet images - Extracts labels from filenames -
Classifies images using a selected CNN model - Compares classifier
labels to actual labels - Determines whether images are dogs -
Calculates classification statistics - Prints performance results

------------------------------------------------------------------------

## 📂 Project Structure

    Pet_Image_Classifier/
    │
    ├── classify_images.py
    ├── classifier.py
    ├── get_input_args.py
    ├── get_pet_labels.py
    ├── adjust_results4_isadog.py
    ├── calculates_results_stats.py
    ├── print_results.py
    ├── run_models_batch.sh
    ├── dognames.txt
    ├── imagenet1000_clsid_to_human.txt
    │
    ├── pet_images/              # Test pet images
    ├── uploaded_images/         # Custom test images
    └── README.md

------------------------------------------------------------------------

## ⚙️ Installation

### 1️⃣ Create Virtual Environment (Recommended)

    python -m venv venv
    source venv/bin/activate      # Mac/Linux
    venv\Scripts\activate       # Windows

### 2️⃣ Install Dependencies

    pip install torch torchvision

------------------------------------------------------------------------

## 🚀 How to Run the Project

From the project directory, run:

    python classify_images.py --dir pet_images/ --arch vgg --dogfile dognames.txt

### 🔧 Command Line Arguments

  Argument      Description
  ------------- -----------------------------------------------
  `--dir`       Directory containing pet images
  `--arch`      CNN model architecture (alexnet, vgg, resnet)
  `--dogfile`   File containing valid dog names

### Example:

    python classify_images.py --dir pet_images/ --arch resnet --dogfile dognames.txt

------------------------------------------------------------------------

## 🧠 Supported CNN Models

-   AlexNet
-   VGG
-   ResNet

These pretrained models are trained on ImageNet and used for inference
only (no training required).

------------------------------------------------------------------------

## 📊 Output Statistics

The program reports:

-   Total number of images
-   Number of dog images
-   Number of non-dog images
-   Correct breed classifications
-   Correct dog classifications
-   Incorrect classifications
-   Percentage accuracy metrics

------------------------------------------------------------------------

## 📁 Sample Image Categories

The dataset includes:

-   Multiple dog breeds (Beagle, Boxer, Golden Retriever, etc.)
-   Non-dog animals (cat, rabbit, squirrel, owl, etc.)
-   Miscellaneous objects

------------------------------------------------------------------------

## 🎯 Learning Objectives

This project demonstrates:

-   Command-line argument parsing
-   Dictionary data structures
-   Image classification using pretrained CNNs
-   Performance evaluation metrics
-   Modular Python program design

------------------------------------------------------------------------

## 📝 License

This project was completed as part of the AI Programming with Python
Nanodegree program.

------------------------------------------------------------------------

## 👤 Author

Developed for educational purposes.
