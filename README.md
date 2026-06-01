# Soil Type Image Classification

Keras/TensorFlow transfer-learning project to classify soil images into types: Black, Laterite, Peat, Yellow, and Cinder.

## Features
- Transfer learning image classifier using Keras/TensorFlow
- Example notebooks for training and inference
- Exported models: `Model.h5`, `my_model.h5`, and `save_model/`

## Repository structure
- `soil-type-image-classification.ipynb` — main notebook for training/evaluation
- `transfer_learning.ipynb` — transfer learning experiments
- `Model.h5`, `my_model.h5` — saved Keras models
- `save_model/` — SavedModel export
- `soiltypes/` — dataset folders (one subfolder per class)

Example dataset layout:

```
soiltypes/
  blacksoil/
  Cinder Soil/
  Laterite Soil/
  Peat Soil/
  Yellow Soil/
```

## Requirements
- Python 3.8+
- TensorFlow 2.x
- Pillow, numpy

Install (recommended inside a virtualenv):

```bash
pip install tensorflow pillow numpy
```

## Quick start
1. Open and run `soil-type-image-classification.ipynb` to train or evaluate the model.
2. Use `Model.h5` or `save_model/` for inference in your application.

### Inference example (Python)

```python
from tensorflow import keras
model = keras.models.load_model('Model.h5')
# preprocess image -> img_tensor
pred = model.predict(img_tensor)
# map predictions to classes
```

## Notes
- The notebooks include data preprocessing, augmentation, and transfer-learning setup.
- Class names come from the subfolder names under `soiltypes/`.

## License
Choose a license for your project (e.g., MIT). Add a `LICENSE` file if desired.

---
If you want, I can also add a `requirements.txt`, a small inference script, or prepare this for direct upload to GitHub.
