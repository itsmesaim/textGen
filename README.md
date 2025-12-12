# Audio Transcription Tool

Transcribe audio files to text and PDF using OpenAI Whisper API.

## Quick Setup
```bash
# Create virtual environment
python -m venv venv

# Activate it
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows

# Install requirements
pip install -r requirements.txt

# Create .env file and add your API key
echo "OPENAI_API_KEY=your-key-here" > .env

# Run
jupyter notebook
```

## Usage

1. Place audio file in folder
2. Open `audio_transcription.ipynb`
3. Change filename in Cell 3
4. Run all cells
5. Get `.txt` and `.pdf` outputs