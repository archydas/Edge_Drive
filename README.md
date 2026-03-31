# 🚘 EdgeDrive: Real-Time Drivable Space Segmentation

## 📌 Project Overview

EdgeDrive is a real-time drivable space segmentation system designed for Level-4 autonomous vehicles.
It robustly identifies safe driving regions under challenging conditions such as fog, rain, glare, and night environments.

The system leverages a hybrid deep learning architecture with condition-aware feature modulation to maintain performance across varying environmental conditions.

---

## 🧠 Model Architecture

The model consists of:

* Encoder: MobileNet-inspired inverted residual blocks
* Attention: Squeeze-and-Excitation (SE) blocks
* Context Module: Atrous Spatial Pyramid Pooling (ASPP)
* Decoder: Multi-stage feature fusion with skip connections
* Auxiliary Head: Edge-aware supervision
* Condition Head: Environmental classification (Clear, Rain, Fog, Night, Glare)

### Key Innovations:

* Tri-Component Boundary-Aware Loss
* Environmental Condition Embedding
* Self-supervised auxiliary learning

---

## 📊 Dataset Used

* **Dataset**: nuScenes v1.0-mini
* **Samples**: ~400 front-camera images
* **Labels**: Generated using hybrid synthetic + geometric methods
* **Conditions Covered**:

  * Clear
  * Rain
  * Fog
  * Night
  * Glare

---

## ⚙️ Setup & Installation

```bash
git clone <your-repo-link>
cd EdgeDrive

pip install -r requirements.txt
```

---

## ▶️ How to Run

### Train the model:

```bash
python train.py
```

### Run Streamlit Demo:

```bash
streamlit run app.py
```

---

## 📈 Results

| Metric          | Value   |
| --------------- | ------- |
| Accuracy        | ~97%    |
| Mean IoU (mIoU) | ~0.80   |
| Boundary F1     | ~0.75   |
| Precision       | ~0.94   |
| Recall          | ~0.79   |
| F1 Score        | ~0.86   |
| FPS (INT8)      | ~75 FPS |
| Latency         | ~16 ms  |

---

## 🖼 Example Outputs

* Drivable region highlighted in green
* Undrivable region highlighted in red

(See `/outputs` folder)

---

## 🚀 Key Highlights

* Real-time inference capability
* Robust to environmental variations
* Lightweight architecture for edge deployment
* Quantization-ready (INT8)

---

## 📌 Future Work

* Integration with LiDAR fusion
* Temporal consistency across frames
* Lane-aware segmentation refinement

---

## 👨‍💻 Team

* Sankalp Pradhan
* Team EdgeDrive
