# Flower Classification Dataset:

## Overview

This is a flower image dataset with **5 classes**. Each image has been converted into a fixed-length
numeric feature vector, so you can train standard machine learning models directly on the features
without working with raw pixels.

- **Task:** predict the flower class of each image
- **Training samples:** 4,044
- **Features per sample:** 128 (numeric)
- **Classes:** daisy, dandelion, rose, sunflower, tulip

## Files

| File | Rows | Description |
|---|---|---|
| `flower_train_features.csv` | 4,044 | Feature matrix: 128 columns (named `0` … `127`), one row per image |
| `flower_train_labels.csv` | 4,044 | Column `label`: class id (0–4) of each row |
| `flower_train_filenames.csv` | 4,044 | Column `filename`: path of the image behind each row, e.g. `daisy/100080576_f52e8ee070_n.jpg` |
| `flower_label_mapping.csv` | 5 | Columns `label_id`, `class_name`: maps class ids to flower names |
| `train_data/` | 4,044 images | The original images, in one folder per class |

**All three per-sample files are row-aligned:** row *i* of the features, row *i* of the labels and
row *i* of the filenames describe the same image. Do not sort or shuffle one file without the others.

Paths in `flower_train_filenames.csv` are relative to the `train_data/` folder.

### Label mapping

| label_id | class_name | training samples |
|---|---|---|
| 0 | daisy | 752 |
| 1 | dandelion | 1,040 |
| 2 | rose | 560 |
| 3 | sunflower | 721 |
| 4 | tulip | 971 |

The classes are **not balanced**

## How the features were made

The features were extracted with a **pretrained deep learning model** (a convolutional neural network
trained on a large general-purpose image collection). Each image was resized and center-cropped to
224×224 pixels, passed through the network, and summarized as a 128-dimensional vector.

- All values are **non-negative** and on a **similar scale** across the 128 features.

## How to use this data

- **Training:** use **only the features and labels** (`flower_train_features.csv` + `flower_train_labels.csv`).
  Do not train on the raw images.
- **Analysis:** the images are provided so you can **look at the actual image of a specific sample**,
  for example to inspect misclassified samples, look at examples from each class, or explain what your
  model gets wrong. Use `flower_train_filenames.csv` to find the image for any row.

### Example (Python)

```python
import pandas as pd
import matplotlib.pyplot as plt
from PIL import Image

X = pd.read_csv("flower_train_features.csv").values          # (4044, 128)
y = pd.read_csv("flower_train_labels.csv")["label"].values    # (4044,)
files = pd.read_csv("flower_train_filenames.csv")["filename"]
classes = pd.read_csv("flower_label_mapping.csv").set_index("label_id")["class_name"]

# Show the image behind sample i
i = 123
plt.imshow(Image.open(f"train_data/{files[i]}"))
plt.title(f"sample {i}: {classes[y[i]]}")
plt.axis("off")
plt.show()
```

## Test phase

Test data will be shared later and contains **features only, no labels**:

- `flower_test_features.csv`: same 128 columns as the training features
- `flower_test_ids.csv`: column `id`, row-aligned with the test features

Submit your predictions as a CSV with one row per test sample and two columns:

```
id,prediction
t001,3
t002,2
...
```

`prediction` is the class id (0–4) 