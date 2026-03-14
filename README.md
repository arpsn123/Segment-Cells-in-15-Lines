
# Segment Cells in ~15 Lines

## Open-Source Microscopy Segmentation with Cellpose

Modern biological image analysis no longer requires complex pipelines, expensive proprietary software, or heavy infrastructure.

With modern open-source deep learning models such as **Cellpose**, accurate cell segmentation can be achieved using **just Python and a few lines of code**.

This repository demonstrates how microscopy images can be automatically segmented using a **minimal Python pipeline**, showing how powerful open-source tools have become for scientific workflows.

The goal of this project is simple:

> Show that modern deep-learning segmentation can be implemented in **about 15 lines of Python**.

---

# Project Overview

This repository demonstrates a **minimal yet practical workflow for automated cell segmentation** using Cellpose.

The notebook processes microscopy images by:

1. Loading raw microscopy images
2. Performing simple intensity normalization
3. Running the Cellpose segmentation model
4. Saving the segmentation masks automatically

The entire pipeline is intentionally minimal in order to highlight how simple modern segmentation workflows can be.

No proprietary software is required.

No complex configuration is required.

Only Python and open-source libraries.

---

# The Core Idea

Traditional biological image segmentation workflows often involve:

* GUI-based tools such as ImageJ or Fiji
* manual threshold tuning
* morphological filtering pipelines
* proprietary biomedical imaging software

While these tools are powerful, they can be difficult to automate and reproduce.

Modern deep-learning segmentation models provide an alternative approach.

With libraries like **Cellpose**, segmentation becomes a simple and reproducible Python workflow that can run locally on a GPU.

This repository illustrates how these modern tools can dramatically simplify image analysis pipelines.

---

# Minimal Segmentation Pipeline

The segmentation workflow implemented here consists of only a few simple steps:

```
Load microscopy images
        ↓
Normalize intensity values
        ↓
Run Cellpose segmentation
        ↓
Save segmentation masks
```

Despite this simplicity, the model can accurately segment cellular structures in microscopy images.

---

# Example Code (~15 Lines)

```python
import numpy as np
from PIL import Image
from cellpose import models
import os

model = models.CellposeModel(gpu=True)

for file in os.listdir("images"):

    img = np.array(Image.open(f"images/{file}"))

    p1,p99 = np.percentile(img,(1,99))
    img = np.clip(img,p1,p99)
    img = (img-p1)/(p99-p1)

    masks,_ = model.eval(img)

    Image.fromarray(masks.astype(np.uint16)).save(f"segmented/{file}")
```

With just a few lines of code, it becomes possible to **automatically segment entire collections of microscopy images**.

---

# Repository Structure

```
CellPose-3D-Organoid-Cell-Segmentation/

images/
normalized/
segmented/

2D+3D_Segmentation_of_Nuclei+Cytoplasm_using_Cellpose.ipynb
README.md
```

The notebook demonstrates the full workflow using example microscopy images.

---

# Requirements

The project requires only a few standard Python libraries:

```
cellpose
numpy
pillow
```

Install them using pip:

```
pip install cellpose numpy pillow
```

GPU acceleration is optional but recommended for faster segmentation.

---

# Why This Repository Exists

One of the motivations behind this repository is to demonstrate how **accessible modern deep-learning tools have become**.

What once required large software ecosystems can now be done with:

```
Python
+
Open-source models
+
a few lines of code
```

This dramatically lowers the barrier for researchers who want to apply modern segmentation techniques to their microscopy data.

---

---
The Input Dataset :

---

# Acknowledgment

This implementation follows ideas and code demonstrated in the Sreenivas B's tutorial and shared resources. Their work helped make this project possible.

---
