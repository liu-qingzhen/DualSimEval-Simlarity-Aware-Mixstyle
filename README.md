# DualSimEval-Simlarity-Aware-Mixstyle
# DualSimEval & Similarity-Aware MixStyle for Insulator Defect Detection

This repository contains the code and data resources for our paper:

> **Insulator Self-Blast Defect Detection via DualSimEval and Similarity-Aware MixStyle Using Synthetic and Few-Shot Real-World Data**  
> Qingzhen Liu, Yadong Liu, Yingjie Yan, Haoyu Xu, Qian Jiang, Xiuchen Jiang


---

## 🔎 Introduction
Insulator defect detection plays a critical role in ensuring the safe and reliable operation of power transmission systems.  
However, real defect samples are scarce due to high cost, low frequency, and confidentiality constraints.  
To tackle this, we propose a **two-stage framework**:

1. **Dual Similarity Evaluation (DualSimEval)**  
   - Evaluates fidelity of synthetic data to the real domain  
   - Penalizes redundancy within the synthetic dataset  
   - Assigns quality scores to each synthetic sample for reweighting

2. **Similarity-Aware MixStyle**  
   - Reduces style discrepancies between synthetic and real data  
   - Transfers style from top-k most similar real images  
   - Performs region-specific style adaptation (foreground/background)
<img src="https://github.com/user-attachments/assets/a2009c5d-0aac-4944-b9e4-5fc1449c1e18" alt="fig1" width="50%">

---

## 🌐 DualSimEval

![DualSimEval Overview](https://github.com/user-attachments/assets/4e5e286c-d65e-4a4d-a4f8-c93109616f75)


---
## 🎨 Similarity-Aware MixStyle

![Similarity-Aware MixStyle](https://github.com/user-attachments/assets/3e0f7afe-8b97-44f6-a8cf-378ea690c81a)

---

## 📊 Example Results

- **DualSimEval Similarity Scores**

![Similarity Visualization](https://github.com/user-attachments/assets/697b5b4a-577b-4bb3-bfeb-eaf55cd3bc17)

- **Similarity-Aware MixStyle Results**

![MixStyle Results](https://github.com/user-attachments/assets/4bd9c37f-3927-47bc-b540-e5e2cd340d4f)


