# OCR Sirekap

A deep-learning optical character recognition (OCR) notebook for Sirekap images. It covers image cleanup, label preparation, a CNN + RNN model trained with CTC loss, and prediction.

## Notebook

`OCR Sirekap.ipynb` is organised into these stages:

1. Managing of images - checking resolution and adjusting rotation, brightness and skew.
2. Managing of labels - cropping the label regions from the images and preprocessing the label text.
3. Data preprocessing - splitting the images and visualizing samples.
4. Model - a convolutional feature extractor followed by recurrent layers and a custom CTC layer.
5. Training and prediction - training the OCR model and decoding its output with CTC.

## Tech stack

Python, TensorFlow / Keras, OpenCV, Pillow, NumPy, pandas, Matplotlib, Jupyter.

## Notes

The image dataset is not included in the repository. There is no requirements file; install the libraries imported at the top of the notebook.
