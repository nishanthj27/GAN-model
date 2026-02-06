# GAN Project

This project implements a Generative Adversarial Network (GAN) using TensorFlow and Keras to generate images based on a custom dataset.

## Project Structure
- `model.ipynb`: Main Jupyter notebook for building and training the GAN.
- `newGAN.ipynb`, `real.ipynb`: Additional notebooks for experiments or alternative models.
- `data/`: Directory for datasets (e.g., MNIST or custom images).
- `samples/`: Directory for generated image samples.

## Requirements
- Python 3.9+
- TensorFlow
- Keras
- NumPy
- Matplotlib

## Setup
1. (Recommended) Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install tensorflow matplotlib numpy
   ```
3. Place your training images in the appropriate folder (e.g., `data/MNIST/raw/` or as specified in the notebook).

## Usage
Open `model.ipynb` in Jupyter Notebook or VS Code and run all cells to train the GAN. Generated images will be saved in the project directory.

## Notes
- Adjust dataset paths in the notebook as needed for your data.
- Training for 10,000 epochs may take a long time depending on your hardware.

## License
This project is for educational purposes.
