# Satellite Change Detection using U-Net++

## Model
- U-Net++
- ResNet34 Encoder
- segmentation_models_pytorch

## Dataset
LEVIR-CD

## Setup
1. Install requirements
2. Download/access the dataset
3. Download model weights from the Google Drive link below
4. Run the notebook in Google Colab

## Input
- Before Image (RGB)
- After Image (RGB)
- Combined as 6-channel input

## Output
- Binary Change Mask

## Results
- Validation IoU: 0.7007
- Test IoU: 0.7062

## Repository Contents
- SatelliteDetection.ipynb
- README.md

## Additional Files

Due to GitHub size limits, trained model weights (`best.pt`) and other large project files are available in the Google Drive folder below:

Google Drive Folder: https://drive.google.com/drive/folders/1mJTtBnLcaDypFWL17Cgam__vg-0y-DUS?usp=sharing


## Author
Soniya Shah
