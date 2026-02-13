# Brain Tumor Segmentation: Global Otsu vs Sauvola Adaptive Thresholding

A comparative study of global and adaptive thresholding techniques for brain tumor segmentation in MRI images using the BRISC 2025 dataset.

## 📋 Table of Contents

- [Overview](#overview)
- [Methods](#methods)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Key Findings](#key-findings)
- [Dependencies](#dependencies)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## 🔬 Overview

This project implements and compares two thresholding methods for automatic brain tumor segmentation:

- **Global Otsu Thresholding**: A global method that computes a single threshold for the entire image
- **Sauvola Adaptive Thresholding**: A local adaptive method that computes different thresholds for different image regions

The comparison is performed using two standard segmentation metrics:
- **Dice Similarity Coefficient (DSC)**
- **Jaccard Index (IoU - Intersection over Union)**

## 🧠 Methods

### 1. Global Otsu Thresholding

**Principle:**
- Assumes the image contains two classes (tumor and background)
- Finds optimal threshold by minimizing intra-class variance
- Uses a single threshold value for the entire image

**Advantages:**
- Simple and computationally efficient
- Parameter-free
- Works well for images with bimodal histograms

**Limitations:**
- Assumes uniform illumination
- Sensitive to intensity variations across the image
- May fail for heterogeneous tumors

### 2. Sauvola Adaptive Thresholding

**Principle:**
- Computes local threshold for each pixel based on local statistics
- Adapts to local image characteristics
- Formula: `T(x,y) = m(x,y) × [1 + k × (s(x,y)/R - 1)]`

**Parameters:**
- `window_size = 25`: Size of local window
- `k = 0.2`: Sensitivity parameter

**Advantages:**
- Handles non-uniform illumination
- Adapts to local intensity variations
- Better for heterogeneous tumors

**Limitations:**
- Computationally more expensive
- Requires parameter tuning
- May over-segment in homogeneous regions

## 📊 Dataset

**BRISC 2025 (Brain Tumor Segmentation Challenge 2025)**

- **Source**: [Kaggle BRISC 2025 Dataset](https://www.kaggle.com/datasets/briscdataset/brisc2025)
- **Images Processed**: 3,933 MRI slices
- **Format**: JPG images with corresponding binary masks
- **Structure**:
  ```
  brisc2025/
  └── segmentation_task/
      └── train/
          ├── images/
          │   └── brisc2025_train_XXXXX_*.jpg
          └── masks/
              └── brisc2025_train_XXXXX_*.jpg
  ```

## 🛠️ Installation

### Prerequisites

- Python 3.7+
- pip package manager

### Install Dependencies

```bash
pip install numpy scikit-image scikit-learn matplotlib jupyter
```

Or using the requirements file:

```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Running the Notebook

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/brain-tumor-segmentation.git
   cd brain-tumor-segmentation
   ```

2. **Update the dataset path** in the notebook:
   ```python
   dataset_path = "/path/to/brisc2025/segmentation_task/train/images"
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook Project_1.ipynb
   ```

4. **Run all cells** to:
   - Load and process all images
   - Apply both segmentation methods
   - Calculate performance metrics
   - Generate visualizations

### Expected Output

The notebook generates:

1. **Console Output**: Performance metrics for both methods
2. **Visualizations**: 
   - Sample segmentation results
   - Box plot comparisons
   - Overlay visualizations (Ground Truth in red, Otsu in green, Sauvola in blue)

## 📈 Results

### Performance Metrics (BRISC 2025 Dataset)

| Method | Dice Score | Std Dev | Jaccard Index | Std Dev |
|--------|-----------|---------|---------------|---------|
| **Otsu (Global)** | 0.4488 | 0.2376 | 0.3396 | 0.2135 |
| **Sauvola (Adaptive)** | 0.5195 | 0.2400 | 0.4010 | 0.2344 |

### Key Performance Differences

- **Dice Score**: Sauvola performs better by **+0.0707** (15.8% improvement)
- **Jaccard Index**: Sauvola performs better by **+0.0614** (18.1% improvement)

### Visual Comparison

![Sample Segmentation Results](sample_visualization.png)

*Sample showing original MRI, ground truth mask, Otsu segmentation, Sauvola segmentation, and overlay comparison*

## 🔍 Key Findings

### When Otsu Performs Better:
- ✅ Uniform intensity distribution in tumor regions
- ✅ Clear bimodal histograms (distinct tumor/background separation)
- ✅ Homogeneous, well-defined tumor boundaries
- ✅ When computational speed is critical

### When Sauvola Performs Better:
- ✅ Intensity inhomogeneity (MRI bias field artifacts)
- ✅ Heterogeneous tumor appearance
- ✅ Variable contrast across different image regions
- ✅ Complex, infiltrative tumor margins
- ✅ When accuracy is more important than speed

### Overall Conclusion

**Sauvola Adaptive Thresholding** outperforms Global Otsu by approximately **15-18%** across both metrics. This demonstrates the advantage of **local adaptive methods** over **global methods** for brain tumor segmentation in MRI, primarily due to:

1. **Intensity Inhomogeneity**: MRI images naturally exhibit non-uniform intensity distributions
2. **Tumor Heterogeneity**: Brain tumors often show varying intensities (necrosis, enhancement, edema)
3. **Local Adaptation**: Different regions benefit from region-specific thresholds

## 📦 Dependencies

```
numpy>=1.19.0
scikit-image>=0.18.0
scikit-learn>=0.24.0
matplotlib>=3.3.0
jupyter>=1.0.0
```

## 📁 Project Structure

```
brain-tumor-segmentation/
├── Project_1.ipynb          # Main Jupyter notebook
├── README.md                # This file
├── requirements.txt         # Python dependencies
├── sample_result.png        # Sample visualization output
├── comparison_boxplot.png   # Box plot comparison
└── results/                 # Output directory (created at runtime)
```

## 🔬 Evaluation Metrics

### Dice Similarity Coefficient (DSC)

**Formula**: `Dice = 2 × |A ∩ B| / (|A| + |B|)`

- Range: 0 (no overlap) to 1 (perfect overlap)
- More sensitive to true positives
- Commonly used in medical image segmentation

### Jaccard Index (IoU)

**Formula**: `Jaccard = |A ∩ B| / |A ∪ B|`

- Range: 0 (no overlap) to 1 (perfect overlap)
- More strict than Dice score
- Penalizes both false positives and false negatives equally

**Relationship**: `Dice = 2 × Jaccard / (1 + Jaccard)`

## 🔄 Reproducibility

To ensure reproducible results:

1. Use the exact dataset version from Kaggle
2. Python 3.7+ with specified package versions
3. Process images in the same order (sorted by filename)
4. Use the same parameters:
   - Sauvola `window_size = 25`
   - Sauvola `k = 0.2`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Future Work

Potential improvements and extensions:

- [ ] Test additional adaptive thresholding methods (Niblack, Wolf, etc.)
- [ ] Implement post-processing (morphological operations)
- [ ] Compare with deep learning approaches (U-Net, etc.)
- [ ] Add preprocessing steps (bias field correction, normalization)
- [ ] Parameter optimization for Sauvola method
- [ ] Multi-class segmentation (edema, enhancement, necrosis)
- [ ] 3D volume processing

## 📚 References

1. **Otsu, N.** (1979). "A threshold selection method from gray-level histograms." *IEEE Transactions on Systems, Man, and Cybernetics*, 9(1), 62-66.

2. **Sauvola, J., & Pietikäinen, M.** (2000). "Adaptive document image binarization." *Pattern Recognition*, 33(2), 225-236.

3. **Dice, L. R.** (1945). "Measures of the amount of ecologic association between species." *Ecology*, 26(3), 297-302.

4. **Jaccard, P.** (1912). "The distribution of the flora in the alpine zone." *New Phytologist*, 11(2), 37-50.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- Your Name - [GitHub Profile](https://github.com/yourusername)

## 🙏 Acknowledgments

- BRISC 2025 dataset providers
- Kaggle for hosting the dataset
- The scikit-image community for excellent documentation

## 📧 Contact

For questions or feedback, please:
- Open an issue on GitHub
- Contact: your.email@example.com

---

**Note**: This project is for educational and research purposes. The segmentation results should be validated by medical professionals before any clinical application.

---

*Last Updated: February 2026*
