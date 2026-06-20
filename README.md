# CSCI 503 - AI Image Generation Project
**East Texas A&M University | Summer I 2026**

This project uses the Stability AI API to generate an AI image of a student struggling to use artificial intelligence to build a project in a classroom setting at East Texas A&M University.

---

## Folder Structure

```
SumI2026_CSCI503/
├── notebooks/
│   └── generate_image.ipynb   # Main Jupyter notebook
├── images/                    # Generated images saved here
├── docker/
│   ├── Dockerfile             # Docker image definition
│   └── docker-compose.yml     # Docker Compose configuration
├── requirements.txt           # Python dependencies
├── .env                       # API key (NOT committed to git)
├── .gitignore
└── README.md
```

---

## Setup Instructions

### Step 1: Add your Stability AI API Key
Open the `.env` file in the project root and add your key:
```
STABILITY_API_KEY=your_key_here
```
Get your key at: https://platform.stability.ai/account/keys

### Step 2: Run with Docker (Recommended)
```bash
cd docker
docker-compose up --build
```
Then open your browser to: http://localhost:8888

### Step 3: Run without Docker (Local)
```bash
pip install -r requirements.txt
jupyter notebook notebooks/generate_image.ipynb
```

---

## Output
Generated images are saved automatically to the `/images/` folder with a timestamp filename.

---

## Dependencies
- Python 3.11
- Jupyter Notebook
- Stability AI SDK
- Pillow (image processing)
- python-dotenv (environment variables)
- requests
