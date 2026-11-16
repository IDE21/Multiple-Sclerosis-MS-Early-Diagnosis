# Multiple Sclerosis (MS) Detection from Brain MRI

A deep learning model that tells MS apart from Alzheimer's stages, brain tumours and healthy brains in MRI slices, trained on the 8-class **MCND** dataset.

> ⚠️ **Research and education only.** This is not a medical device and must not be used for clinical diagnosis.

## Results (held-out test split, 1,640 images)

**Test accuracy: 0.966** · Test loss: 0.108

| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| AD_MildDemented | 0.99 | 1.00 | 0.99 | 90 |
| AD_ModerateDemented | 1.00 | 1.00 | 1.00 | 6 |
| AD_VeryMildDemented | 0.97 | 0.95 | 0.96 | 224 |
| BT_glioma | 0.99 | 0.97 | 0.98 | 162 |
| BT_meningioma | 0.97 | 0.97 | 0.97 | 153 |
| BT_pituitary | 0.99 | 1.00 | 0.99 | 174 |
| **MS** | **0.90** | **0.91** | **0.90** | 141 |
| Normal | 0.96 | 0.97 | 0.96 | 690 |
| **Macro avg** | **0.97** | **0.97** | **0.97** | 1,640 |

MS is the hardest class (F1 0.90).

<p float="left">
  <img src="results/confusion_matrix_1.png" width="45%" />
  <img src="results/confusion_matrix_2.png" width="45%" />
</p>

## Method

- **Model:** MobileNet (ImageNet-pretrained, Keras) with fine-tuning.
- **Data split:** 44,192 train / 1,639 validation / 1,640 test images.
- **Training:** Adam, `EarlyStopping` (patience 15 on `val_loss`), `ReduceLROnPlateau`, best checkpoint saved as `best_mobilenet_model.h5`.

## Dataset

[Multi-Class Neurological Disorder (MCND)](https://www.kaggle.com/datasets/alifatahi/multi-class-neurological-disorder-mcnd-dataset) on Kaggle. It is not included in this repo; download it from Kaggle.

## Run it

The notebook was written for Google Colab (paths start with `/content/`).

1. Open `Multiple_Sclerosis_MS_Early_Diagnosis.ipynb` in Colab.
2. Download the MCND dataset from Kaggle into `/content/`.
3. Run all cells.

To run locally: `pip install -r requirements.txt`, then change the `/content/` paths to your local dataset folder.

## Limitations

- Images are split without patient IDs. If the dataset holds several slices per patient, the same patient can appear in train and test, and real-world accuracy would be lower.
- The trained weights are not published yet.

## License

Code: [MIT](LICENSE). The dataset follows its Kaggle license.
