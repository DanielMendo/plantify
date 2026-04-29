# Models

Shared ML assets used by the API. Stored at the monorepo root so the Docker build can copy them without being inside `api/`.

## Files

| File | Size | Description |
|---|---|---|
| `plant_disease_model.keras` | ~29 MB | Pre-trained TensorFlow/Keras classifier |
| `class_names.json` | — | Ordered list of 23 class labels |

## Supported classes

| Plant | Classes |
|---|---|
| Apple | Apple scab · Black rot · Cedar apple rust · Healthy |
| Corn | Cercospora leaf spot · Common rust · Northern leaf blight · Healthy |
| Bell pepper | Bacterial spot · Healthy |
| Potato | Early blight · Late blight · Healthy |
| Tomato | Bacterial spot · Early blight · Late blight · Leaf mold · Septoria leaf spot · Spider mites · Target spot · Yellow leaf curl virus · Mosaic virus · Healthy |

## Model input

- Image resized to the model's expected input shape
- Preprocessing handled by `api/utils/image.py`
- Output: softmax probability over 23 classes

## Git LFS

If the model file exceeds 100 MB in future versions, track it with Git LFS:

```bash
git lfs install
git lfs track "*.keras"
git add .gitattributes
```
