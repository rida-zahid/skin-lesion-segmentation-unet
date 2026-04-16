# U-Net based Skin Lesion Segmentation (ISIC 2018)

A U-Net based deep learning model for skin lesion segmentation using the **ISIC 2018** dataset. The model segments dermoscopic images by predicting binary masks that isolate the lesion region.

---

## Overview

This project implements a custom U-Net architecture with:
- Encoder–bottleneck–decoder structure with skip connections
- Custom **Dice Coefficient** and **IoU** metrics
- Evaluation using Precision, Recall, Binary Accuracy, and MSE
- Trained on the ISIC 2018 skin lesion segmentation dataset

---

## Dataset

**ISIC 2018 Task 1 – Lesion Boundary Segmentation**  
Download the dataset from: https://challenge.isic-archive.com/data/#2018

Expected folder structure:
```
ISIC 2018/
├── images/       # .jpg dermoscopic images
└── masks/        # .png binary segmentation masks
```

After downloading, update the `image_path` and `mask_path` variables in the notebook to point to your local dataset directory.
Note: Dataset paths should be updated according to your local system before running the notebook.

---

## Model Architecture

The U-Net consists of:

- **Initial conv block**: 32 filters
- **Encoder**: 4 blocks with [64, 128, 256, 512] filters + MaxPooling
- **Bottleneck**: 1024 filters (two conv layers)
- **Decoder**: 4 blocks with [512, 256, 128, 64] filters + Conv2DTranspose + additive skip connections
- **Output**: 1×1 Conv with Sigmoid activation

---

## Requirements

Install dependencies with:

```bash
pip install -r requirements.txt
```

| Package | Version |
|---|---|
| TensorFlow | ≥ 2.10.0 |
| NumPy | ≥ 1.23.0 |
| Matplotlib | ≥ 3.6.0 |
| Seaborn | ≥ 0.12.0 |
| scikit-learn | ≥ 1.1.0 |
| Pillow | ≥ 9.0.0 |

---

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/unet-skin-segmentation.git
   cd unet-skin-segmentation
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook U-Net.ipynb
   ```

4. Update the dataset paths in the notebook:
   ```python
   image_path = "path/to/ISIC 2018/images"
   mask_path  = "path/to/ISIC 2018/masks"
   ```

5. Run all cells.

---

## Training Configuration

| Parameter | Value |
|---|---|
| Image Size | 256 × 256 |
| Batch Size | 32 |
| Epochs | 10 |
| Optimizer | Adam (lr = 0.0002) |
| Loss | Binary Crossentropy |
| Train / Val / Test Split | 80% / 10% / 10% |

---

## Results

The model was evaluated on the test set with the following performance:

- Test Loss: 0.2356  
- Test Accuracy: 0.9199  
- Test Precision: 0.8217  
- Test Recall: 0.8439  
- Test Dice Coefficient: 0.7279  
- Test IoU: 0.6077  
- Test MSE: 0.0599  

The results show good segmentation performance with balanced precision and recall, and stable generalization on unseen test data.

## Output

The trained model is saved as:
```
Skin_cancer_Segmentation.h5
```

---

## Notes

- The notebook contains hardcoded Windows paths (`C:\Users\rubab\...`) — update these to your own dataset location before running.
- GPU is recommended for training. The model can be trained on CPU but will be significantly slower.
