# 🛡️ Threatly – Harm Risk Analyzer

A machine learning–powered web application that analyzes viral text and video content for potential real-world harm — helping users pause and think before spreading misinformation, hate speech, scams, or violent content.

---

## 🔍 What It Does

Threatly takes viral content (text or video) as input and:
- Classifies the type of harm (e.g., Violence, Medical Misinformation, Scam, Hate Speech)
- Assigns a **risk score** from 0–100%
- Provides an **explanation** of why the content is flagged
- Fetches **real official warnings** from authorities like WHO, RBI, and government bodies using the Tavily search API
- Recommends a **recommended action** (e.g., "Do not share. Report immediately.")

---

## 🚀 Demo

> Run locally using Streamlit (see setup below)

---

## 🧠 Harm Categories Detected

| Category | Authority Referenced |
|---|---|
| Violence / Incitement | Law enforcement agencies |
| Medical Misinformation | World Health Organization (WHO) |
| Hate Speech / Targeting | Government authorities |
| Scam / Financial Fraud | Reserve Bank of India (RBI) |
| Panic / Fear-Inducing Misinformation | Government advisory bodies |
| Potential Video Misinformation | Government fact-check units |

---

## 🛠️ Tech Stack

- **Python** – Core logic and ML model
- **Streamlit** – Web application interface
- **Scikit-learn** – ML model training (`harm_model.pkl`)
- **Tavily API** – Real-time official warning search
- **Jupyter Notebook** – Model training and experimentation

---

## 📁 Project Structure

```
Threatly/
├── app.py              # Streamlit web app (main entry point)
├── model.py            # ML model definition and prediction logic
├── harm_model.pkl      # Trained ML model (serialized)
├── training/           # Notebooks and data used for model training
├── requirements.txt    # Python dependencies
└── .gitignore
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/Ponkarthika1316/Threatly.git
cd Threatly
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables
Create a `.env` file in the root directory:
```
TAVILY_API_KEY=your_tavily_api_key_here
```
Get your free API key at [tavily.com](https://tavily.com)

### 4. Run the app
```bash
streamlit run app.py
```

---

## 💡 How to Use

1. Choose input type: **Text** or **Video**
2. Paste viral content or upload a video file
3. Click **Analyze Harm Risk**
4. View the risk score, harm type, explanation, and official warnings

---

## 🎯 Use Case

In an era of rapidly spreading misinformation, Threatly acts as a personal fact-check assistant — especially useful before forwarding viral WhatsApp messages, social media posts, or videos.

---

## 👩‍💻 Author

**Ponkarthika** – AI & Data Science Student  
[GitHub](https://github.com/Ponkarthika1316)

---

## 📌 Note

This is a prototype application built as a learning project. The harm detection logic uses keyword-based rules combined with a trained ML model and is intended for educational purposes.
