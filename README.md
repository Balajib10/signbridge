# 🤟 SignBridge — Indian Sign Language (ISL) Translator

> An AI-powered, browser-based Indian Sign Language translation platform supporting real-time gesture recognition, sentence formation, and bilingual output (English & Tamil).

---

## 🚀 Features

- **Live Gesture Detection** — Real-time hand landmark tracking via MediaPipe Hands
- **LSTM Gesture Recognition** — Temporal sequence model (10-frame × 42-feature) trained in-browser with TensorFlow.js
- **Sentence Builder** — Detected words assembled into sentences with deduplication
- **AI NLP Correction** — Raw gesture words rewritten into grammatically correct English & Tamil via LLM
- **Text → Sign** — Text input converted to ISL GIF animations with alphabet fallback
- **Voice → Sign** — Web Speech API converts spoken words to sign animations (en-US / ta-IN)
- **Data Collector** — Webcam-based recording of 10-frame landmark sequences with wrist-relative normalization
- **Model Trainer** — In-browser LSTM training pipeline: Input(10×42)→LSTM(128)→LSTM(64)→Dense(64)→Softmax
- **Dataset Manager** — View, filter, export (JSON/CSV), and delete training data
- **Gesture Dictionary** — Admin CRUD for bilingual gesture entries with GIF URLs
- **Translation History** — Logged history of all translation sessions
- **Bilingual UI** — Full English / Tamil interface toggle

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Tailwind CSS, shadcn/ui, Framer Motion |
| Hand Tracking | MediaPipe Hands (CDN, browser-native) |
| ML Training | TensorFlow.js 4.10 (in-browser LSTM) |
| AI NLP | LLM API (via Base44 integrations) |
| Backend / DB | Base44 BaaS (entities, auth, file storage) |
| Speech | Web Speech API (SpeechRecognition + SpeechSynthesis) |
| Routing | React Router v6 |
| State | TanStack React Query v5 |

---

## 📁 Project Structure

```
signbridge/
├── pages/
│   ├── Home.jsx              # Dashboard & stats
│   ├── LiveTranslator.jsx    # Camera + LSTM + sentence builder + AI NLP
│   ├── DataCollector.jsx     # 10-frame sequence recorder
│   ├── ModelTrainer.jsx      # In-browser LSTM training
│   ├── DatasetManager.jsx    # Dataset CRUD & export
│   ├── TextToSign.jsx        # Text → GIF animations
│   ├── VoiceToSign.jsx       # Speech → sign animations
│   ├── Dictionary.jsx        # Gesture dictionary management
│   ├── History.jsx           # Translation history
│   └── GitHubExport.jsx      # This page
├── components/
│   ├── HandTracker.jsx       # MediaPipe camera component
│   ├── GifPlayer.jsx         # Sign animation player
│   ├── SentenceCorrector.jsx # AI NLP grammar correction
│   ├── LanguageContext.jsx   # EN/TA i18n context
│   └── LanguageToggle.jsx    # Language switch UI
├── entities/
│   ├── GestureData.json      # Training samples schema
│   ├── GestureDictionary.json# Sign dictionary schema
│   ├── TrainedModel.json     # Model metadata schema
│   └── TranslationHistory.json
├── Layout.jsx                # App shell + sidebar navigation
└── globals.css               # Tailwind + Inter + Noto Sans Tamil
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/signbridge-isl.git
cd signbridge-isl
```

### 2. Install dependencies
```bash
npm install
```

### 3. Configure Base44 backend
- Create a free account at [base44.com](https://base44.com)
- Create a new app and copy the App ID
- Set the App ID in your environment:
```bash
VITE_BASE44_APP_ID=your_app_id_here
```

### 4. Run the development server
```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🧠 How Gesture Recognition Works

```
Camera → MediaPipe Hands → 21 landmarks (x,y each = 42 values)
       → Wrist-relative normalization + max-distance scaling
       → Sliding 10-frame buffer → LSTM input [10 × 42]
       → LSTM(128) → LSTM(64) → Dense(64) → Softmax
       → Confidence ≥ 90% → Majority vote (5/10 frames)
       → Confirmed gesture → Sentence buffer
       → AI NLP → Grammatically correct EN + TA output
```

---

## 📊 Model Architecture

```
Input:   [batch, 10, 42]         # 10 frames, 42 features
LSTM:    128 units (return_sequences=True)
Dropout: 30%
LSTM:    64 units
Dropout: 30%
Dense:   64 units, ReLU
Output:  N units, Softmax        # N = number of gesture classes
```

Training config: Adam optimizer, Categorical Crossentropy loss, 70 epochs, batch 32, 20% validation split.

---

## 📸 Landmark Normalization

```javascript
// Wrist-relative coordinates
relative_x = x_i - wrist_x
relative_y = y_i - wrist_y

// Scale invariant
max_dist = max(sqrt(rx² + ry²) for all landmarks)
normalized = relative / max_dist
```

This makes predictions independent of hand position and camera distance.

---

## 🗣️ Supported Gestures (default)

| Gesture | English | Tamil |
|---|---|---|
| hello | Hello | வணக்கம் |
| thank_you | Thank You | நன்றி |
| yes | Yes | ஆம் |
| no | No | இல்லை |
| help | Help | உதவி |
| please | Please | தயவுசெய்து |
| sorry | Sorry | மன்னிக்கவும் |
| good | Good | நல்லது |
| bad | Bad | கெட்டது |
| love | Love | அன்பு |

Custom gestures can be added via the Data Collector.

---

## 📋 Data Collection Guide

1. Open **Data Collector** page
2. Select or add a gesture label
3. Click **Start Recording** — hold the gesture clearly
4. Collect **300–500 samples** per gesture (different angles, lighting)
5. Open **Model Trainer** — click **Train Model**
6. Wait for LSTM training to complete (saved to browser localStorage)
7. Open **Live Translator** — the model loads automatically

---

## 👨‍💻 Author

Built for the college project on **Accessibility Technology** and **AI-powered Communication**.

---

## 📄 License

MIT License — free to use, modify, and distribute.
