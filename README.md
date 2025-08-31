# 😊 EmoGen — Real-Time Emotion Detection (Computer Vision)

## Overview

EmoGen is a real-time facial emotion recognition app that runs on a standard webcam. It detects faces with OpenCV, classifies emotions with either a pretrained CNN (Keras/TensorFlow) or DeepFace, overlays results on the video stream, logs detections, and can play alerts for selected emotions.

**Why it matters:** demonstrates end-to-end skills in computer vision, deep learning, real-time processing, UX overlays, logging, and deployment.

## Features

- 🎥 Live video with face detection (OpenCV Haar Cascades)
- 🤖 Two engines:
  - Local Keras/TensorFlow model (`emotion_model.h5`) – 7 emotions
  - DeepFace plug-and-play emotion analysis (multi-face)
- 📝 Logging to TXT/CSV with timestamps
- 🔔 Audio alerts (pygame) for selected emotions (e.g., sad/angry)
- 🖼️ Snapshots: save annotated frames with one keypress
- 👥 Multi-face support (DeepFace path)

## Emotions Detected

`angry, disgust, fear, happy, sad, surprise, neutral`

## Project Structure

```
emogen/
├─ models/
│  └─ emotion_model.h5           # pretrained Keras model (48×48 grayscale)
├─ snapshots/                    # saved frames (auto-created)
├─ alert.wav                     # optional sound for alerts
├─ emotion_report.txt            # TXT log (Keras path)
├─ emotion_log.csv               # CSV log (DeepFace path)
├─ run_keras.py                  # OpenCV + Keras/TensorFlow implementation
└─ run_deepface.py               # OpenCV + DeepFace implementation
```

## Quick Start

### 1) Environment
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install opencv-python numpy tensorflow pandas pygame deepface
# Optional (GPU): pip install tensorflow[and-cuda]
```

### 2) Files
- Put your model at `models/emotion_model.h5` (Keras path).
- Add an `alert.wav` in the project root if you want sound alerts.

### 3) Run
**Keras/TensorFlow path**
```bash
python run_keras.py
# keys: q = quit, s = save snapshot
```

**DeepFace path**
```bash
python run_deepface.py
# keys: q = quit
```

## How It Works

1. **Capture**: webcam frames via `cv2.VideoCapture(0)`  
2. **Detect**: faces with OpenCV Haar Cascade → `detectMultiScale(...)`  
3. **Preprocess**: convert to grayscale, resize to 48×48, normalize  
4. **Infer**:  
   - **Keras**: `tf.keras.models.load_model(...); model.predict(...) → argmax`  
   - **DeepFace**: `DeepFace.analyze(frame, actions=["emotion"], enforce_detection=False)`  
5. **Render & Side-effects**: draw boxes/labels, play sound (optional), write logs  

## Configuration

- **Alert emotions**: update the list (e.g., `["sad","angry"]`) in the code.  
- **Cascade file**: uses OpenCV’s built-in `haarcascade_frontalface_default.xml`.  
- **Performance tips**: resize frames (e.g., 640×480), skip frames, and leverage GPU TensorFlow if available.  

## Real-World Use Cases

- User studies & UX testing: observe aggregate emotional responses (opt-in) to UI changes.  
- Interactive installations / demos: live emotion overlays for kiosks or exhibits.  
- EdTech / Presentations: basic engagement signals (e.g., happy/surprised) during workshops.  
- Mental-health research prototypes: with ethics approvals to explore non-diagnostic signals.  
- Retail testing: lab-based experiments on content reactions (consenting participants).  
- Portfolio website widget: deploy a simplified browser-based demo to showcase CV skills.  

**Important:** These are non-diagnostic signals and must be used with consent, safeguards, and awareness of model bias & limitations.

## Roadmap

- Confidence scores & adjustable thresholds  
- FPS overlay + performance profiling  
- DNN face detector alternative for robustness  
- Streamlit/Gradio web UI + Docker image  
- Model card (dataset, bias, limitations)  
- Cloud/demo deployment (e.g., Vercel + WebRTC or server backend)  

## Ethics, Privacy & Limitations

- **Consent & privacy**: run only with informed consent; avoid any covert use.  
- **Bias & fairness**: emotion models may generalize unevenly across demographics; treat outputs as signals, not facts.  
- **No medical claims**: this is not a diagnostic tool.  
- **Data handling**: logs/snapshots are local; manage retention and protection responsibly.  

## Tech Stack

- **Languages**: Python (optionally JavaScript if web-deployed)  
- **Computer Vision**: OpenCV  
- **Deep Learning**: TensorFlow/Keras, DeepFace  
- **Utilities**: NumPy, Pandas, Pygame, datetime  
- **Deployment (examples)**: Flask/FastAPI + Docker, or Streamlit/Gradio; host on Heroku/Vercel as appropriate  

## References

- OpenCV Haar Cascades  
- TensorFlow/Keras model loading  
- [DeepFace GitHub](https://github.com/serengil/deepface)  
- On limitations & ethics of emotion recognition  

## Author

Built as a portfolio project to demonstrate real-time CV + DL engineering, model integration, responsible AI considerations, and deployment readiness.
