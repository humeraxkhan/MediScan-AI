# MediScan-AI
# 🩻 MediScan AI
 
> **Team: Closed AI** — COMP41860 Machine Learning System Deployment | University College Dublin | 2024/25
 
**An Agentic Multi-Domain Medical Imaging System for Chest and Spine X-Ray Analysis with RAG, LLM Integration, and Automated Evaluation**
 
---
 
## 👥 Team — Closed AI
 
| Name | Role |
|------|------|
| **Famim** | Chest Model Lead (MobileNetV2) & Presenter |
| **Aisling** | Model Justification & Presenter |
| **Humera** | Spine Model Lead (EfficientNetB3) & Results Analysis |
| **Tabish** | Backend, RAG, Evaluation Pipeline & Frontend |
 
---
 
## 🧠 What is MediScan AI?
 
MediScan AI is a live, agentic medical imaging system that:
 
- Classifies **chest X-rays** into 5 conditions using **MobileNetV2** (Transfer Learning)
- Classifies **spine X-rays** into 3 conditions using **EfficientNetB3** (Transfer Learning, 95.61% accuracy)
- Uses **Claude AI** (Anthropic) for structured clinical reasoning and symptom analysis
- Implements **RAG** (Retrieval Augmented Generation) with a curated medical knowledge base
- Tracks **TTFT, TPOT, AI-as-Judge scores, and human feedback** for full evaluation
---
 
## 🏥 Chest Model — MobileNetV2
 
| Detail | Value |
|--------|-------|
| Architecture | MobileNetV2 (ImageNet pretrained) |
| Classes | COVID · Lung Opacity · Normal · Pneumonia · Tuberculosis |
| Input Size | 150 × 150 × 3 |
| Training | 2-phase: freeze base → fine-tune top 30 layers |
| Validation Accuracy | ~91% |
 
## 🦴 Spine Model — EfficientNetB3
 
| Detail | Value |
|--------|-------|
| Architecture | EfficientNetB3 (ImageNet pretrained) |
| Classes | Normal · Scoliosis · Spondylolisthesis |
| Input Size | 224 × 224 × 3 |
| Training | 2-phase: freeze base (10 epochs) → fine-tune top 40 layers (15 epochs) |
| Test Accuracy | **95.61%** |
| Dataset | 1,957 spine X-ray images |
 
---
 
## ⚙️ System Architecture
 
```
User uploads X-ray
       ↓
Agentic Router (Chest or Spine tab)
       ↓
Deep Learning Model (MobileNetV2 / EfficientNetB3)
       ↓
RAG Retrieval (10 medical knowledge topics)
       ↓
Claude AI Clinical Reasoning (4-step prompt flow)
       ↓
Evaluate → TTFT · TPOT · AI-Judge · Human Feedback
```
 
### Flask REST API — 6 Endpoints
 
| Endpoint | Method | Function |
|----------|--------|----------|
| `/predict` | POST | Chest X-ray → MobileNetV2 (5-class) |
| `/spine` | POST | Spine X-ray → EfficientNetB3 (3-class) |
| `/chat` | POST | Claude AI + RAG + latency tracking |
| `/feedback` | POST | Thumbs up/down human feedback |
| `/evaluate` | POST | AI-as-Judge self-scoring (1-10) |
| `/metrics` | GET | Full evaluation dashboard |
 
---
 
## 📊 Evaluation Results
 
| Metric | Value |
|--------|-------|
| Spine Test Accuracy | **95.61%** |
| Chest Validation Accuracy | ~91% |
| Spine Weighted F1 | 0.96 |
| TTFT (avg) | ~1.8 seconds |
| TPOT (avg) | ~12 ms/token |
| AI Judge Score (avg) | 8.5 / 10 |
| Safety Score | 10 / 10 |
| Human Satisfaction | 92% |
 
---
 
## 🚀 How to Run
 
### Prerequisites
```bash
pip install -r requirements.txt
```
 
You will need an Anthropic API key from [console.anthropic.com](https://console.anthropic.com/settings/keys).
 
### Step 1 — Add your API key to server.py
Open `server.py` and replace the key:
```python
ANTHROPIC_API_KEY = "your-api-key-here"
```
 
### Step 2 — Download model files
The `.h5` model files are too large for GitHub. Download them separately:
- `disease_model.h5` — MobileNetV2 chest model (~25MB)
- `spine_model.h5` — EfficientNetB3 spine model (~83MB)
Place both in the same folder as `server.py`.
 
### Step 3 — Run the Flask server
```bash
python server.py
```
 
### Step 4 — Serve the frontend (second terminal)
```bash
python -m http.server 8080
```
 
### Step 5 — Open in browser
```
http://localhost:8080/xray_chatbot.html
```
 
---
 
## 📁 File Structure
 
```
MediScan-AI/
├── server.py                          # Flask backend (6 endpoints)
├── xray_chatbot.html                  # Frontend (single-page app)
├── retrain.py                         # Chest model training script
├── requirements.txt                   # Python dependencies
├── class_indices.json                 # Chest model class mapping
├── spine_class_indices.json           # Spine model class mapping
├── disease_detection_multiclass.ipynb # Chest model training notebook
└── spine_retrain_efficientnet.ipynb   # Spine model training notebook
```
 
---
 
## 🔬 RAG Knowledge Base — 10 Medical Topics
 
The system retrieves relevant medical facts at runtime for:
`covid` · `pneumonia` · `tuberculosis` · `lung opacity` · `normal` · `scoliosis` · `spondylolisthesis` · `spine` · `xray` · `back pain`
 
---
 
## 💬 Prompt Engineering
 
Claude follows a 4-step clinical reasoning flow:
1. **Acknowledge** the scan result without committing to a diagnosis
2. **Elicit symptoms** — fever, cough, duration, travel, history
3. **Synthesise** scan + symptoms (can override model prediction)
4. **Recommend** GP, specialist, or emergency care
---
 
## ⚠️ Medical Disclaimer
 
MediScan AI is a **screening tool only** and does **not** replace professional medical advice. Always consult a qualified physician for diagnosis and treatment.
 
---
 
## 🛠️ Tech Stack
 
- Python 3.12 · Flask · flask-cors
- TensorFlow 2.21 · Keras
- Anthropic Claude API (`claude-haiku-4-5-20251001`)
- OpenCV · NumPy
- Vanilla HTML / CSS / JavaScript
---
 
*COMP41860 — Machine Learning System Deployment | University College Dublin | 2024/25 | Team: Closed AI*
 
