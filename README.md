# Tomato Leaf Disease Classifier

A deep learning project that identifies common tomato leaf diseases from a single photo. It uses a fine-tuned MobileNetV2 model built with PyTorch, and includes a Gradio web app so anyone can upload a leaf image and get a prediction.

## Overview

Plant diseases can reduce crop yields if they are not caught early. This project explores whether a lightweight image classification model can recognise tomato leaf diseases quickly and accurately, small enough to run on modest hardware.

## Classes

The model predicts one of six classes:

1. Early blight
2. Late blight
3. Septoria leaf spot
4. Leaf mold
5. Yellow leaf curl virus
6. Healthy

## Features

- Transfer learning with MobileNetV2 (PyTorch)
- Image preprocessing: resize to 224x224 and ImageNet normalisation
- Interactive Gradio demo that shows the top 3 predicted classes with confidence scores
- Runs entirely in Google Colab, no local setup needed

## Project Structure

- `notebooks/DM_pro_training.ipynb`: trains and tunes the model
- `notebooks/DM_pro_test.ipynb`: loads the trained model and launches the Gradio app

## How to Run

1. Upload the dataset and notebooks to Google Drive under `crop_project/`.
2. Open the training notebook in Google Colab, switch to a GPU runtime, and run all cells. This saves the model to `crop_project/models/tuned_fold0_n2000.pt`.
3. Open the test notebook and run all cells.
4. Open the public Gradio link printed in the last cell and upload a tomato leaf photo.

## Dataset

Tomato Leaf Dataset: add the source link here (for example Kaggle or PlantVillage).

## Results

Add your accuracy, precision, recall, and confusion matrix here.

## Limitations

- Trained on tomato leaves only, so it will not work for other plants.
- This is a research prototype, not a replacement for expert agricultural advice.
- Accuracy may drop on photos with cluttered backgrounds or poor lighting.

## Tech Stack

Python, PyTorch, torchvision, Gradio, Google Colab

## License

MIT
