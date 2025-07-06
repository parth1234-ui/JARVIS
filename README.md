# Jarvis-2025

A voice-activated personal assistant with face authentication, hotword detection, and chatbot integration.

## Features
- Face authentication using OpenCV
- Hotword detection ("Jarvis", "Alexa") using Porcupine
- Voice commands and responses
- Chatbot integration via HuggingChat
- Web-based frontend using Eel

## Requirements
- Python 3.10
- See `requirements.txt` for all Python dependencies
- [HuggingChat cookies](https://github.com/Soulter/hugging-chat-api) for chatbot functionality
- Webcam and microphone

## Setup

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd Jarvis-2025
```

### 2. Create and activate a virtual environment
```bash
# Windows (Python 3.10 required)
py -3.10 -m venv envJarvis310
source envJarvis310/Scripts/activate
```

### 3. Install dependencies
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Add HuggingChat cookies
- Export your HuggingChat cookies as described [here](https://github.com/Soulter/hugging-chat-api)
- Save the file as `backend/cookie.json`

### 5. Ensure audio file exists
- Place `start_sound.mp3` in `frontend/assets/audio/`

### 6. Run the project
```bash
python run.py
```

## Docker Compose

This project includes a Docker Compose setup for easy execution.

### 1. Build and run with Docker Compose
```bash
docker-compose up --build
```

- The app will be available at [http://localhost:8000](http://localhost:8000)

## .gitignore
- The virtual environments (`envJarvis/`, `envJarvis310/`) and sensitive files like `backend/cookie.json` are ignored by git.

## Troubleshooting
- If you encounter errors related to missing packages, install them with `pip install <package>` in your virtual environment.
- For PyAudio issues, ensure you are using Python 3.10 and have the correct wheel installed.

## License
MIT 
