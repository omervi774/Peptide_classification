# Deep Learning for Peptide Classification

This project implements a deep learning model for classifying peptides based on their amino acid sequences. It uses a fully connected neural network trained on various peptide datasets and applies one-hot encoding to represent amino acid sequences.

## Overview

- **One-hot encoding** for amino acid sequences
- Fully connected neural network (MLP) architecture
- Training and evaluation on multiple allele-specific peptide datasets
- Visualization of loss and accuracy during training
- Threshold-based binary classification

## Features

- Reads and combines positive/negative samples from multiple files
- Applies one-hot encoding (20×9 = 180) for peptide sequences
- Trains a feedforward neural network using PyTorch
- Plots training loss and accuracy
- Outputs evaluation metrics for classification performance

## Requirements

- Python 3.7+
- PyTorch
- NumPy
- scikit-learn
- pandas
- matplotlib
- tqdm

Install dependencies via:

```bash
pip install torch numpy scikit-learn pandas matplotlib tqdm
```

## Running the Notebook

1. Make sure the following peptide data files are in the working directory:
   - `negs.txt`
   - `A2402_pos.txt`
   - `A0101_pos.txt`
   - `A0301_pos.txt`
   - `A0207_pos.txt`
   - `A0203_pos.txt`
   - `A0201_pos.txt`
2. Launch Jupyter Notebook and run all cells in `peptide_classification.ipynb`.

## Notes

- Peptides are encoded as flattened 180-length vectors (20 amino acids × 9 positions).
- The model outputs predictions over 6 classes (or binary labels using a threshold of 0.5).
- Customizable architecture and hyperparameters.

## License

This project is intended for educational and research use.
