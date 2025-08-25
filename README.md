# Computer Vision-Based Smart Parking Monitoring System 🚗🅿️

## Overview
This project introduces a scalable computer vision solution to optimize parking space utilization at **Arizona State University (ASU)** using deep learning and image classification. The system automatically identifies incorrectly parked vehicles (line straddling, blocking spaces, overlapping) and flags violations in real time. By reducing manual monitoring, the solution enhances fairness, efficiency, and user experience for students, staff, and visitors.

---

## Objectives
- Develop a computer vision model capable of detecting proper vs. improper parking.
- Demonstrate real-time violation detection through a pilot simulation.
- Provide ASU Parking Services with a scalable, automated tool to improve compliance and reduce operational strain.

---

## Problem Statement
Parking inefficiencies at ASU garages cause:
- Reduced usable spots during peak hours.
- Congestion and frustration for commuters.
- Increased risk of vehicle damage.
- Wasted time and resources for students, staff, and visitors.

---

## Solution Architecture
**End-to-End Pipeline**:
1. **Input Data** – Captured via smartphones or CCTV feeds.  
2. **Preprocessing** – Frame extraction, resizing, normalization, and augmentation.  
3. **Model Development** – Transfer learning using **MobileNetV2** pretrained on ImageNet.  
4. **Violation Decision Logic** – Detects boundaries, checks alignment with lines, flags violations.  
5. **System Outputs** – Real-time alerts to Parking Services + dashboard logging.

---

## Dataset & Preprocessing
- **600+ labeled images** split into “Good Parking” and “Bad Parking.”  
- Images resized to 224×224 pixels and normalized.  
- Data augmentation applied (shifting, shearing, rotation) to expand dataset size.  
- Train-validation split: **80% / 20%**, stratified for label balance.

---

## Model Setup
- **Base Model**: MobileNetV2 (pretrained on ImageNet, frozen base layers).  
- **Added Layers**:
  - Global Average Pooling  
  - Dense(128 units, ReLU)  
  - Dense(1 unit, Sigmoid)  
- **Loss**: Binary Crossentropy  
- **Optimizer**: Adam  
- **Training**: 10 epochs, batch size 32.

---

## Results
- Achieved high validation accuracy through transfer learning and careful augmentation.  
- Confusion Matrix visualization showed strong classification performance in detecting violations.  
- Improved validation/test accuracy by ~50% after manual data cleaning.

---

## Limitations & Risks
- **Lighting conditions**: Accuracy drops in low-light or with faded parking lines.  
- **Camera blind spots**: Fixed angles may miss violations.  
- **Biases**: Training data imbalance may skew results toward specific car sizes or garage types.  
- **Privacy concerns**: Continuous visual monitoring raises policy/ethics issues.  
- **Scalability costs**: Hardware, storage, and compute resources are required for full deployment.

---

## Roadmap
- ✅ Proof-of-concept model with image dataset.  
- ✅ Data augmentation and fine-tuned MobileNetV2.  
- 🔄 Integration with live camera feeds for real-time violation detection.  
- 🔄 Deployment at scale across ASU parking garages.  
- 🔄 Expansion to other smart city applications (traffic monitoring, public safety, etc.).

---

## Tech Stack
- **Languages**: Python  
- **Libraries**: TensorFlow / Keras, OpenCV, NumPy, Matplotlib, scikit-learn  
- **Model**: MobileNetV2 with transfer learning  
- **Environment**: Jupyter/Colab, Google Drive for dataset management

---

## Team Contributions
- **Joseph Tseng** – CV Model Development, Architecture, QA  
- **Sahil Walia** – Model Fine-tuning, Data Augmentation, Transfer Learning, Demo Execution  
- **Saketh Gurram** – Data Gathering, Cleaning, Testing  
- **Matthew Nordwick** – Presentation Design, QA  
- **Man-Ling Kao** – Team Support & Delivery  

---

## References
- [TensorFlow Data Augmentation](https://www.tensorflow.org/tutorials/images/data_augmentation)  
- [Keras Transfer Learning Guide](http://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html)  
- [Student Transportation & Commuting](https://www.bestcolleges.com/resources/student-transportation-commuting/)  

---

## Acknowledgement
This project was developed as part of **CIS515: AI & Data Analytics Strategy** under the guidance of **Dr. Hina Arora** at Arizona State University. We leveraged **GenAI tools** to assist with research, model development, and presentation.
