# Brain Tumor Segmentation Project

This project focuses on the segmentation of brain tumors from MRI scans using deep learning techniques. The implementation includes different model architectures and training approaches for accurate tumor detection and localization.

## Project Structure

- `brain-tumor complete for testing.ipynb`: Jupyter notebook containing the complete testing pipeline for brain tumor segmentation.
- `brain-tumor unet++ & localisation.ipynb`: Jupyter notebook implementing UNet++ architecture and tumor localization.
- `model_per_class.h5`: Pre-trained model weights file for per-class segmentation.
- `model_x81_dcs65.h5`: Pre-trained model weights file with specific configuration (81 epochs, 0.65 dice coefficient).

## Features

- Implementation of advanced deep learning models for medical image segmentation
- Support for different network architectures including UNet++
- Tumor localization capabilities
- Pre-trained models for quick inference
- Comprehensive testing and evaluation pipeline

## Requirements

To run this project, you'll need:

- Python 3.6+
- TensorFlow 2.x
- Keras
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook
- Other standard ML/DL libraries

## Getting Started

1. Clone this repository
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter notebooks to explore the implementation:
   - For complete testing: `brain-tumor complete for testing.ipynb`
   - For UNet++ and localization: `brain-tumor unet++ & localisation.ipynb`

## Usage

1. Load the pre-trained models for inference
2. Use the provided notebooks to test the models on new MRI scans
3. The models can segment different tumor regions and localize tumors in the brain scans

## Models

- `model_per_class.h5`: Model trained for per-class segmentation
- `model_x81_dcs65.h5`: Model trained for 81 epochs with dice coefficient of 0.65

## Results

(Add your model performance metrics, sample outputs, and visualizations here)

## References

- [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- [UNet++: A Nested U-Net Architecture for Medical Image Segmentation](https://arxiv.org/abs/1807.10165)
- [Brain Tumor Segmentation Challenge](https://www.med.upenn.edu/cbica/brats2020/)

## License

[Specify your license here, e.g., MIT, Apache 2.0, etc.]

## Contact

[Your Name] - [Your Email]
Project Link: [GitHub Repository URL]
