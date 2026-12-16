# RowdyHacks Projects

Two security-focused hackathon projects built at RowdyHacks (UTSA).

| Project | Event | What it is |
| --- | --- | --- |
| [DeepDetech'd](#deepdetechd-deepfake-video-detector) | RowdyHacks 2025 | Deepfake video screening prototype with face detection and Grad-CAM explanations |
| [Bank Lab](bank-lab-local/) | RowdyHacks 2026 prep | Isolated fictional bank target for a Red vs. Blue cyber range, with an opt-in SQL injection training scenario |

## DeepDetech'd: deepfake video detector

A FastAPI service samples frames from an uploaded video, finds faces with OpenCV's SSD face detector, scores each face crop with a ResNet-18 classifier, and returns Grad-CAM heatmaps that show which regions drove the score. A Streamlit front end lets a user upload a clip and view the result.

**Status:** Hackathon prototype. The full pipeline (frame extraction, face detection, scoring, Grad-CAM) runs end to end, but the classifier is not trained on a deepfake dataset, so the score is a placeholder rather than a real detection.

### Layout

- `backend/app.py`: FastAPI app (`/health`, `/debug/cam`, `/score`)
- `backend/detectors/faces.py`: frame extraction and SSD face cropping
- `backend/inference.py`: ResNet-18 scoring and Grad-CAM overlay
- `backend/explain/cam.py`: Grad-CAM implementation
- `backend/test_backend.py`: sends a video to the API and saves the first heatmap
- `frontend/app_streamlit.py`: Streamlit UI

### Run it

Requires Python 3.11+. Download OpenCV's `deploy.prototxt` and `res10_300x300_ssd_iter_140000.caffemodel` into a `models/` folder at the repository root.

```sh
pip install -r requirements.txt
cd backend && uvicorn app:app --reload        # API on http://127.0.0.1:8000
cd frontend && streamlit run app_streamlit.py # UI
python backend/test_backend.py path/to/clip.mp4
```

## Bank Lab

See [`bank-lab-local/README.md`](bank-lab-local/README.md). The bank runs only on an isolated, loopback-bound Docker network with synthetic data. The SQL injection route is off by default and is meant for local training only.

## Team

Built as a team at RowdyHacks; Diego led the bank lab and the Streamlit front end.
