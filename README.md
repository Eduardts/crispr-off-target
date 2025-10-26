# CRISPR Off-Target Scorer

A deep learning model for predicting CRISPR off-target effects using nanopore sequencing data.

## Project Structure

```
crispr-off-target/
├── data/
│   └── public_fast5_subset/   # Subset of public fast5 files (dummy data)
├── src/
│   ├── dataset.py             # PyTorch Dataset for fast5 files
│   ├── model.py               # 1-D CNN model definition (PyTorch-Lightning)
│   ├── train.py               # Training script
│   └── predict.py             # Prediction script
├── web_demo/
│   ├── app.py                 # Flask/Streamlit app for web demo
│   └── requirements.txt       # Web demo dependencies
├── README.md
└── requirements.txt           # Python dependencies (pytorch, pytorch-lightning, h5py)
```

## Overview

Deep learning system for predicting CRISPR/Cas9 off-target effects using 1D CNN on nanopore sequencing data.

## License

MIT License
