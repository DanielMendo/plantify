# Dataset

## Source

**Plant Disease Detection** — available on Kaggle:
https://www.kaggle.com/datasets/karagwaanntreasure/plant-disease-detection

A variant of the **PlantVillage** dataset with 23 classes and ~35,726 images.

## Download

### Option A — from Colab using kagglehub

```python
import kagglehub
import os

os.environ['KAGGLE_API_TOKEN'] = 'YOUR_TOKEN_HERE'
path = kagglehub.dataset_download('karagwaanntreasure/plant-disease-detection')
```

### Option B — manual

1. Go to https://www.kaggle.com/datasets/karagwaanntreasure/plant-disease-detection
2. Download the zip
3. Extract into `ml/data/`

## Expected structure

```
ml/data/
└── Dataset/
    ├── Apple___Apple_scab/
    ├── Apple___Black_rot/
    ├── ...
    └── Tomato_healthy/
```

## Notes

- The `ml/data/` folder is listed in `.gitignore` — the dataset is not tracked in the repo.
- Total: 23 classes, ~35,726 images.
- See `docs/classes.md` for the full class breakdown.
