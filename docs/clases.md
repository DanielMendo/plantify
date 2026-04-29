# Model Classes

The model detects **23 classes** across 5 crops.

| Index | Class | Crop | Condition |
|-------|-------|------|-----------|
| 0 | `Apple___Apple_scab` | Apple | Apple scab |
| 1 | `Apple___Black_rot` | Apple | Black rot |
| 2 | `Apple___Cedar_apple_rust` | Apple | Cedar apple rust |
| 3 | `Apple___healthy` | Apple | Healthy |
| 4 | `Corn_(maize)___Cercospora_leaf_spot Gray_leaf_spot` | Corn | Gray leaf spot |
| 5 | `Corn_(maize)___Common_rust_` | Corn | Common rust |
| 6 | `Corn_(maize)___Northern_Leaf_Blight` | Corn | Northern leaf blight |
| 7 | `Corn_(maize)___healthy` | Corn | Healthy |
| 8 | `Pepper__bell___Bacterial_spot` | Bell pepper | Bacterial spot |
| 9 | `Pepper__bell___healthy` | Bell pepper | Healthy |
| 10 | `Potato___Early_blight` | Potato | Early blight |
| 11 | `Potato___Late_blight` | Potato | Late blight |
| 12 | `Potato___healthy` | Potato | Healthy |
| 13 | `Tomato_Bacterial_spot` | Tomato | Bacterial spot |
| 14 | `Tomato_Early_blight` | Tomato | Early blight |
| 15 | `Tomato_Late_blight` | Tomato | Late blight |
| 16 | `Tomato_Leaf_Mold` | Tomato | Leaf mold |
| 17 | `Tomato_Septoria_leaf_spot` | Tomato | Septoria leaf spot |
| 18 | `Tomato_Spider_mites_Two_spotted_spider_mite` | Tomato | Spider mites |
| 19 | `Tomato__Target_Spot` | Tomato | Target spot |
| 20 | `Tomato__Tomato_YellowLeaf__Curl_Virus` | Tomato | Yellow leaf curl virus |
| 21 | `Tomato__Tomato_mosaic_virus` | Tomato | Mosaic virus |
| 22 | `Tomato_healthy` | Tomato | Healthy |

## Distribution by crop

| Crop | Classes | Total images |
|------|---------|--------------|
| Apple | 4 | ~7,771 |
| Corn | 4 | ~7,316 |
| Bell pepper | 2 | ~2,475 |
| Potato | 3 | ~2,152 |
| Tomato | 10 | ~16,012 |
| **Total** | **23** | **~35,726** |

## Notes

- Tomato dominates the dataset with 10 classes and ~45% of all images.
- `Potato___healthy` is the least represented class (152 images), which may affect prediction accuracy for that class.
- The model uses `class_weight` during training to compensate for class imbalance.
