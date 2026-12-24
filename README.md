# LycheeColor — Deep Learning–Based Grayscale Image Colorization

*Digital Image Processing — Semester Project*  
**FAST-NUCES Lahore · Fall 2025**

LycheeColor restores plausible color to grayscale photographs using a convolutional U-Net trained to predict RGB color from luminance, combined with a classical image-processing refinement pipeline and a PySide6 desktop application. The project pairs a learned, data-driven color prior with hand-crafted color-space operations so that the fine detail and edges of the original grayscale image are preserved while its chrominance is reconstructed.

---

## Overview

Colorizing a grayscale image is inherently ill-posed: many color images share the same luminance, so the model must infer likely colors from context. This project approaches the problem in three parts:

1. **Deep color prediction** — a 128×128 U-Net predicts a full RGB image from a single-channel grayscale input.
2. **Luminance-preserving reconstruction** — predictions are averaged across multiple input variants in CIELAB color space, and the full-resolution luminance (`L`) channel of the original image is restored so edges and texture remain intact.
3. **Post-processing** — saturation enhancement and edge-preserving bilateral filtering refine the chrominance (`a`, `b`) channels.

The repository contains the inference code, the Qt desktop GUI, the Kaggle training notebook, a pinned dependency list, and a set of grayscale face images for testing.

---

## Features

- **U-Net colorization model** trained in two stages: general-purpose ImageNet imagery, then fine-tuning on celebrity portraits.
- **Test-time augmentation (TTA)** — seven variants of each input (original, horizontal flip, three gamma corrections, two contrast adjustments) are averaged in LAB space for more stable, less artifact-prone colors.
- **Full-resolution luminance restoration** — the predicted color is upscaled and combined with the original grayscale `L` channel, keeping sharp details.
- **Post-processing pipeline** — LAB luminance alignment, HSV saturation boost, and bilateral-filtered chrominance refinement.
- **PySide6 GUI** — welcome screen with logo, side-by-side display of input / basic color / post-processed results, image picker, and output saving.

---

## Methodology

### Problem Formulation and Loss

The network takes a normalized grayscale image $x \in [0,1]^{128\times128\times1}$ and predicts a three-channel RGB image $\hat{y} \in [0,1]^{128\times128\times3}$ with a sigmoid output layer. Training uses a combined reconstruction loss (named `perceptual_loss` in the code):

$$\mathcal{L} = 0.7\,\mathrm{MSE}(y,\hat{y}) + 0.3\,\mathrm{MAE}(y,\hat{y})$$

MSE penalizes large color errors while MAE keeps predictions from washing out toward desaturated averages.

### Network Architecture

A compact U-Net implemented in Keras/TensorFlow:

- **Encoder:** four blocks of two 3×3 ReLU convolutions with batch normalization and 2×2 max pooling, with filter counts 32 → 64 → 128 → 256.
- **Bottleneck:** two 512-filter convolutions with dropout (0.3 at the preceding level, 0.4 at the bottleneck).
- **Decoder:** 2×2 transposed convolutions with skip connections back to the matching encoder feature maps, followed by 3×3 convolutions with batch normalization at 256 → 128 → 64 → 32 filters.
- **Output:** 1×1 convolution with sigmoid activation producing three RGB channels.

### Two-Stage Training

| Stage | Dataset | Input size | Batch size | Epochs | Learning rate | Best validation loss |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Base training | ImageNet-256 (1000 categories, 100,000 images; 100 per category) | 128×128 | 64 | 20 (early stopped at 19) | 3e-4 | 0.02180 |
| 2. Face fine-tuning | 50k Celebrity Faces dataset | 128×128 | 64 per GPU (128 effective, 2×T4) | 10 | 3e-5 | 0.03055 |

Both stages use on-the-fly `keras.utils.Sequence` data generators that create grayscale/color pairs from RGB images, a 90/10 train-validation split, and `ModelCheckpoint`, `ReduceLROnPlateau`, and `EarlyStopping` callbacks. Training was run on Kaggle GPUs using `MirroredStrategy` for the fine-tuning stage. The fine-tuned face model (`colorization_model_faces.keras`) is the one used by the GUI.

> **A note on the training notebooks:** Most experimentation took place on Kaggle, where dataset and output paths follow the `/kaggle/input/...` and `/kaggle/working/...` convention. `lychee-color-v2.ipynb` is the shared training notebook included here and documents the two-stage pipeline. A few intermediate experiment notebooks lived only on Kaggle and may have been misplaced along the way, and the shared notebook may not be the exact final revision that produced the weights used by the GUI — small tweaks from later runs may not be reflected in it. Treat it as a faithful, runnable reference for reproducing the approach rather than a byte-for-byte record of the final checkpoint; for the exact history of a particular run, the Kaggle notebook outputs and logs are the best place to look.

### Inference and Post-Processing Pipeline

Implemented in `pseudocolor/colorization.py`:

1. **Variant generation** — the grayscale input is resized to 128×128 and passed through seven variants: original, horizontal flip, gamma 0.9, gamma 0.8, gamma 1.2, contrast ×1.1, and contrast ×0.9.
2. **Model prediction & TTA averaging** — each variant is fed to the model; predictions are converted from RGB to CIELAB, and the `a` and `b` channels are averaged across all seven variants.
3. **Color upscaling & luminance replacement** — the averaged LAB image is converted to RGB, upscaled to the original dimensions with bicubic interpolation, converted back to LAB, and its `L` channel is replaced with the original full-resolution grayscale image. This restores the original lightness and edge detail.
4. **Luminance alignment** (`luminance_processing.py`) — reinforces the grayscale `L` channel in LAB space.
5. **Saturation boost** (`saturation_Processing.py`) — multiplies the HSV saturation channel by 1.2.
6. **Guided color refinement** (`advanced_Processing.py`) — applies an edge-preserving bilateral filter to the LAB `a` and `b` channels while leaving `L` untouched, reducing color bleeding across edges.

`colorize_image()` returns three images: the original grayscale input, the basic colorized result, and the fully post-processed result.

---

## Project Structure

```text
.
├── lychee-color-v2.ipynb          # Kaggle notebook: base training + face fine-tuning
├── requirements.txt               # Pinned Python dependencies (TF/Keras, OpenCV, Pillow, PySide6, ...)
├── pseudocolor/
│   ├── colorization.py            # Model loading, TTA inference, colorization pipeline
│   ├── luminance_processing.py    # LAB luminance restoration
│   ├── saturation_Processing.py   # HSV saturation boost
│   ├── advanced_Processing.py     # Bilateral chrominance refinement
│   ├── colorization_model_faces.keras  # Trained weights (not tracked in Git — see below)
│   ├── OUTPUT/                    # Example output image
│   └── test.py, tempCodeRunnerFile.py  # Small development helpers
├── python_qt_gui/
│   ├── main.py                    # Application entry point (loads model, wires up windows)
│   ├── welcome_window.py          # Welcome window and image selection
│   ├── main_ui.py, welcome_ui.py  # Generated Qt UI classes
│   ├── main.ui, welcome.ui        # Qt Designer UI files
│   ├── resources.qrc, resources_rc.py  # Embedded logo resource
│   └── requirements.txt           # PySide6-only subset
└── test_images/                   # Sample grayscale face images for testing
```

---

## Getting Started

### Requirements

- Python 3.10 or 3.11 (the training notebook ran on Python 3.11)
- Pinned packages in `requirements.txt`: TensorFlow 2.20, Keras 3.12, NumPy 2.2, OpenCV 4.12, Pillow 12, Matplotlib 3.10, PySide6 6.10
- A GPU is recommended for inference; CPU works but is considerably slower (seven forward passes per image).

### 1. Set up the environment

From the repository root:

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Windows (Command Prompt)
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt` at the root includes both the colorization stack and the PySide6 GUI dependencies (`python_qt_gui/requirements.txt` only lists the PySide6 subset).

### 2. Obtain the trained model weights

Model files (`*.keras`, `*.h5`) are excluded from Git via `.gitignore` because of their size. To run the application, place the trained face-fine-tuned model at:

```text
pseudocolor/colorization_model_faces.keras
```

If you don't have the exported weights, you can reproduce training with `lychee-color-v2.ipynb`:

1. Upload the notebook to Kaggle and attach the **ImageNet-256** and **50k Celebrity Faces** datasets (or adapt `DATASET_BASE` / `FACE_DATASET_BASE` to local dataset folders).
2. Run the first cell to train the base model on ImageNet-256 and save `colorization_model_256.keras`.
3. Run the second cell to fine-tune on celebrity faces and save `colorization_model_coco_faces.keras`.
4. Rename/copy the resulting fine-tuned `.keras` file to `pseudocolor/colorization_model_faces.keras` in this repository.

Note that the notebook loads the custom `perceptual_loss` function when deserializing models, so the same definition in `pseudocolor/colorization.py` is required at inference time.

### 3. Run the GUI

```bash
cd python_qt_gui
python main.py
```

The welcome window appears with a **Select Image to Colorize** button. Choose a grayscale image (`.png`, `.jpg`, `.jpeg`, `.bmp`) to open the processing window, which shows three panes side by side: **INPUT IMAGE**, **BASIC COLOR**, and **POST PROCCESSING**. Use **SELECT IMAGE** to process another photo and **SAVE OUTPUT** to save the colorized result (PNG or JPG). The saved file is the *basic colorized* image; the post-processed image is displayed for comparison.

### 4. Other entry points

- **Programmatic inference:** from the repository root, import `colorize_image` from `pseudocolor.colorization` and pass an image path plus a loaded Keras model. The standalone `main()` in `pseudocolor/colorization.py` contains Windows-style example paths (`pseudocolor\colorization_model_faces.keras` and a sample image path) that should be adjusted when running on Linux/macOS or with different files.
- **Training:** open `lychee-color-v2.ipynb` in Kaggle or Jupyter with the datasets above. See the note in the [Methodology](#two-stage-training) section regarding Kaggle-specific paths and notebook revisions.

---

## Results and Limitations

The grayscale portraits in `test_images/` are useful for trying the face-tuned model; an example result is also stored in `pseudocolor/OUTPUT/2_output_image.png`. Preserving the original `L` channel keeps the output's luminance and edge structure identical to the input, and TTA averaging reduces the blotchy color artifacts common to single-pass colorization.

Some limitations are worth keeping in mind:

- **Semantic ambiguity:** grayscale input does not uniquely determine color, so the model can assign incorrect but plausible colors (for example, clothing or backgrounds).
- **Domain bias:** fine-tuning on celebrity faces makes the model perform best on portraits; coverage of other subjects is inherited from the ImageNet base stage.
- **Inference cost:** seven model evaluations per image make CPU inference slow, and the GUI loads the model at startup.
- **Training logs:** in the face fine-tuning stage, training-loss logging showed `NaN` in early epochs while validation loss decreased steadily from 0.0479 to 0.03055; the saved checkpoint was selected by validation loss.

---

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Model fails to load / "model not found" | Ensure `pseudocolor/colorization_model_faces.keras` exists and that the model is loaded with `custom_objects={'perceptual_loss': perceptual_loss}`. |
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` inside the activated virtual environment. |
| Logo does not appear in the welcome window | The logo is embedded through `python_qt_gui/resources_rc.py`; if it fails to render, the rest of the application still works normally. |
| Path errors when running `pseudocolor/colorization.py` directly | `MODEL_PATH` and the example image path in that file use Windows backslashes; update them for your OS or call `colorize_image()` directly. |
| Very slow colorization | Expected on CPU — seven TTA variants are processed per image. A CUDA-capable GPU is strongly recommended. |

---

## Team and Acknowledgments

Built as a Fall 2025 Digital Image Processing semester project at **FAST-NUCES Lahore** by **Mohammad Ibraheem**, **Hamza Naveed**, and **Muhammad Zain**.

Thanks to the Kaggle community for the **ImageNet-256** and **50k Celebrity Faces** datasets, and to the TensorFlow/Keras, OpenCV, Pillow, and Qt/PySide6 projects.
