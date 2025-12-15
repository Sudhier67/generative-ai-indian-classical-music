# generative-ai-indian-classical-music
LSTM-based Generative AI system to compose Indian classical raga music using MIDI data.

# 🎵 Generative AI for Indian Classical Music

This project implements a **Generative AI system using LSTM neural networks**
to compose **Indian classical raga-based music** from MIDI data.

The model learns melodic and rhythmic patterns of ragas such as
**Durga, Bhairavi, Abhogi, and Kedar**, and generates new musical sequences
while preserving raga-specific constraints.

---

## 🚀 Key Features
- LSTM-based sequence modeling for music generation
- MIDI preprocessing and encoding using Music21
- Raga-aware constraints to preserve melodic authenticity
- Data augmentation (pitch shift, tempo variation, velocity noise)
- Generation of new MIDI compositions
- Post-processing and refinement using Logic Pro X

---

## 🧠 Model Architecture
- Input: Encoded MIDI note sequences
- Two stacked LSTM layers (128 units)
- Dense layer with Softmax activation
- Loss: Sparse Categorical Cross-Entropy
- Optimizer: Adam

---

## 📊 Results
- Final training loss: **0.0837**
- Generated musically coherent raga-based melodies
- Successfully preserved ascending and descending raga rules

---

## 🛠 Tech Stack
- Python
- TensorFlow / Keras
- LSTM
- Music21, PrettyMIDI
- NumPy
- Google Colab

---

## ▶️ How to Run
```bash
pip install -r requirements.txt
python src/train.py
python src/generate.py
