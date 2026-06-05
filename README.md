# VD-MMNet: A Virality-Driven Multimodal Framework for Analyzing the Spread of Fake News Across Diverse Contexts using Epidemiological Vector Dynamics

---

## 📌 Project Highlights
- **Project Type:** Undergraduate Thesis Project  
- **Domain:** Fake News Detection, Multimodal Deep Learning, Misinformation Analysis  
- **Proposed Model:** VD-MMNet (Virality-Driven Multimodal Network)  
- **Dataset:** Curated subset of the Fakeddit multimodal dataset  
- **Modalities:** Text + Image  
- **Key Contribution:** Introduced an epidemiology-inspired vector dynamics framework for interpretable and stability-aware fake news detection  
- **Approach:** Combines Transformer-based multimodal learning with misinformation propagation dynamics  

---

## 📝 Project Description
The rapid spread of misinformation across online platforms has become a major societal challenge. Traditional fake news detection systems often rely solely on textual content or act as black-box classifiers, limiting their interpretability and robustness.

This thesis proposes **VD-MMNet (Virality-Driven Multimodal Network)**, a novel multimodal deep learning architecture that jointly analyzes textual and visual information to detect fake news. The framework integrates:

- Transformer-based text understanding  
- Vision Transformer (ViT)-based image understanding  
- Multimodal feature fusion  
- Epidemiology-inspired Vector Dynamics (VD) state modeling  
- Stability-aware optimization  

Unlike conventional multimodal classifiers, VD-MMNet introduces an interpretable intermediate state-space representing misinformation behavior and employs a stability-driven training objective to improve prediction reliability.

---

## 🚀 Key Features
- Multimodal fake news detection using both text and image content  
- Transformer-based textual representation learning  
- Vision Transformer (ViT) based visual feature extraction  
- Cross-modal feature fusion mechanism  
- Epidemiology-inspired Vector Dynamics state modeling  
- Stability-aware learning objective  
- Interpretable misinformation state analysis  
- End-to-end deep learning framework  

---

## 📊 Dataset
**Fakeddit Dataset**

The proposed framework was evaluated using a curated subset of the publicly available Fakeddit dataset.

### Dataset Characteristics
- Approximately 32,579 samples  
- Binary classification:
  - Fake News (1)
  - Real News (0)  
- Balanced class distribution  
- Multimodal content:
  - Text (headlines/posts)
  - Images  
- Diverse domains:
  - Politics  
  - Health  
  - Social issues  
  - Memes  
  - Online news content  

### Data Processing
- Text normalization and tokenization  
- Transformer-compatible encoding  
- Image resizing to 224×224  
- ImageNet normalization  
- Data integrity validation  
- Stratified train-validation-test split (80:10:10)  

---

## 🧠 Proposed Architecture

### VD-MMNet Framework

#### 1. Multimodal Representation Learning
- Transformer-based Text Encoder  
- Vision Transformer (ViT) Image Encoder  

#### 2. Controlled Multimodal Fusion
- Joint representation learning from textual and visual modalities  
- Captures semantic inconsistencies between image and text  

#### 3. Vector Dynamics State Modeling
Fused representation is projected into an interpretable five-state misinformation space:

- **P** – Propagation  
- **C** – Credibility  
- **X** – Confusion  
- **H** – Harm  
- **E** – Extinction / Decay  

#### 4. Stability-Aware Classification
- Learnable state evolution mechanism  
- Stability regularization inspired by epidemiological dynamics  
- Final Real/Fake prediction generation  

---

## ⚙️ Technologies Used
- **Programming Language:** Python  
- **Deep Learning Frameworks:** PyTorch, Hugging Face Transformers  
- **Pretrained Models:** BERT, Vision Transformer (ViT)  
- **Libraries:** NumPy, Pandas, Scikit-learn, Matplotlib, Torchvision  
- **Development Environment:** Google Colab  

---

## 📈 Research Contributions
- **Novel Architecture:** Developed VD-MMNet combining multimodal learning with epidemiological vector dynamics  
- **Interpretable Modeling:** Introduced five-dimensional misinformation state space  
- **Stability-Aware Learning:** Designed stability-driven optimization for robustness  
- **Multimodal Intelligence:** Combined textual and visual signals for improved detection  

---

## 🏗️ Repository Structure
```
├── Fake_News_Detection.ipynb   # Complete implementation of VD-MMNet
├── Thesis_Report_final_version.pdf # Thesis report
└── README.md                   # Project documentation
```

---

## 🎯 Future Work
- Real-time misinformation monitoring  
- Multilingual fake news detection  
- Social-network propagation modeling  
- Explainable AI integration (Grad-CAM, SHAP)  
- Deployment-ready misinformation detection systems  

---

## 📖 References
The complete methodology, mathematical formulations, literature review, experimental design, and evaluation details are available in the attached thesis report:
**Fake_news_final_version.pdf**
