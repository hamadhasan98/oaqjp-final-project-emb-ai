# Final project

Emotion Detector: a Flask web application that uses the Watson NLP library to detect
anger, disgust, fear, joy and sadness in a piece of text.

## Run

```bash
python3 -m pip install flask requests
python3 server.py
```

Then open http://localhost:5000. The Watson NLP endpoint is only reachable from the
Skills Network lab environment.

## Test

```bash
python3 test_emotion_detection.py
```
