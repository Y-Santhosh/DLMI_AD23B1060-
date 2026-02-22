## 📂 Projects Overview

### 1️⃣ Brain Tumor Segmentation
**Objective:**  
Segment tumor regions from brain MRI images.

**Key Concepts:**
- Intensity-based segmentation
- Region extraction
- Binary mask generation

**Techniques Used:**
- Thresholding
- Morphological operations
- Post-processing for noise removal

**Evaluation Metrics:**
- Dice Coefficient  
- Jaccard Index (IoU)

---

### 2️⃣ White Blood Cell (WBC) Segmentation
**Objective:**  
Segment **nucleus + cytoplasm** regions of white blood cells.

**Learning Focus:**  
🔹 **Hard vs Soft Clustering**

**Techniques Compared:**
- **K-Means Clustering (Hard Assignment)**
- **Fuzzy C-Means Clustering (Soft Assignment)**

**Key Observations:**
- Hard clustering assigns each pixel to one class
- Soft clustering assigns membership probabilities
- FCM provides smoother and more accurate boundaries

**Evaluation Metrics:**
- Dice Coefficient  
- Jaccard Index  
- Boundary quality comparison

---

### 3️⃣ Retinal Vessel Extraction
**Objective:**  
Extract thin and connected blood vessels from retinal fundus images.

**Key Challenges:**
- Preserving thin vessel structures
- Avoiding broken connectivity
- Handling uneven illumination

**Techniques Used:**
- Window-based thresholding
- Morphological operations
- Noise suppression

**Evaluation Metrics:**
- Dice Coefficient  
- Sensitivity  
- Specificity

---

### 4️⃣ Cell Nuclei Separation
**Objective:**  
Separate **touching and overlapping cell nuclei** in microscopy images.

**Key Challenge:**  
🔹 **Instance segmentation** (separating individual objects)

**Techniques Used:**
- Distance transform
- Marker-controlled watershed
- Morphological preprocessing

**Key Learning Outcome:**
- Understanding over-segmentation vs under-segmentation
- Importance of correct marker selection

---

## 🧪 Technologies & Tools
- Python
- OpenCV
- NumPy
- scikit-image
- scikit-learn
- Matplotlib

(All projects avoid deep learning to emphasize algorithmic understanding.)

---

## 📊 Evaluation Metrics Explained
- **Dice Coefficient:** Measures overlap accuracy
- **Jaccard Index (IoU):** Measures intersection over union
- **Sensitivity:** True positive rate
- **Specificity:** True negative rate

---

## 🎯 Learning Outcomes
✔ Understanding different medical imaging challenges  
✔ Comparing segmentation strategies  
✔ Learning hard vs soft clustering behavior  
✔ Boundary accuracy analysis  
✔ Classical image processing pipelines  

---