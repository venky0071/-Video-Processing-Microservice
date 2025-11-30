
# Video Processing Microservice (Python, FastAPI, FFmpeg, OpenCV)

A Python-based microservice that accepts video uploads via REST API, processes them using FFmpeg and OpenCV, and stores analysis results for later querying.

This project is designed to showcase:
- Python backend development (FastAPI)
- Microservice-style architecture
- Asynchronous video processing
- Integration with FFmpeg and OpenCV
- Clean, production-like structure and documentation

> In a cloud environment, this service can be containerized with Docker and deployed to platforms like Google Cloud Run.  
> For simplicity, this repo uses a local filesystem + SQLite, but the architecture is similar to a real deployment with Cloud Storage and BigQuery.

---

## ✨ Features

- Upload video files via REST API
- Store uploaded videos on disk (can be mapped to Object Storage in cloud)
- Extract basic metadata: duration, frame count, resolution, fps
- Generate frame thumbnails using OpenCV
- Store processing jobs and results in SQLite
- View job status and analysis results via API

---

## 🏗 Tech Stack

- **Language:** Python 3.10+
- **Framework:** FastAPI
- **Processing:** FFmpeg (via `ffmpeg-python`) and OpenCV (`opencv-python`)
- **Database:** SQLite (`sqlalchemy`)
- **Server:** Uvicorn
- **Task Processing:** Simple background worker loop (can be replaced with Celery / Pub/Sub)

---

## 📂 Project Structure

```bash
video-processing-microservice/
├─ app/
│  ├─ main.py                # FastAPI app (API endpoints)
│  ├─ models.py              # SQLAlchemy models (Job, VideoResult)
│  ├─ database.py            # DB session and engine
│  ├─ schemas.py             # Pydantic schemas
│  ├─ worker.py              # Background worker that processes pending jobs
│  └─ video_processor.py     # Core FFmpeg + OpenCV logic
├─ data/
│  ├─ videos/                # Uploaded videos
│  └─ frames/                # Extracted frames / thumbnails
├─ requirements.txt
└─ README.md
