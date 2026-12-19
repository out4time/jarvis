# Jarvis

### A face to your local LLM.
#### Preview here https://out4time.github.io/jarvis/

Jarvis is a desktop assistant that gives your local AI a face. It uses Ollama to run locally downloaded language models and provides a visual interface with voice interaction and animated expressions.

Currently in beta. Still a work in progress.

## Features

- Local AI powered by Ollama
- Animated robot face
- Expressive eyes and natural blinking
- Voice input and text-to-speech
- Listening, thinking, speaking and sleeping states
- Microphone selection and configuration
- Persistent settings
- Designed for local use

## AI Model

Jarvis currently uses:

```powershell
ollama run huihui_ai/lfm2.5-abliterated
```

Ollama acts as the AI provider, allowing Jarvis to communicate with your locally running model.

## Requirements

- Windows 10/11
- Python 3.10+
- Ollama
- A downloaded Ollama model
- Microphone (for voice interaction)

## Installation

**1. Install Ollama**

Download it from https://ollama.com/

**2. Download the model**

```powershell
ollama run huihui_ai/lfm2.5-abliterated
```

**3. Clone the repository**

```powershell
git clone YOUR_REPOSITORY_URL
cd jarvis
```

**4. Install dependencies**

```powershell
py -m pip install -r requirements.txt
```

**5. Start Jarvis**

```powershell
py main.py
```

## Development

Jarvis is built with:

- Python
- PySide6
- Qt Quick / QML
- Ollama
- Speech recognition and text-to-speech

## Roadmap

- [ ] Improved facial animations
- [ ] More natural eye movement and expressions
- [ ] Smooth 60 FPS interface
- [ ] Better voice interaction
- [ ] Microphone testing and selection
- [ ] Remember preferred microphone
- [ ] Improved speech synchronization
- [ ] More customization options

## Beta

Jarvis is still in development. Things might break, features may change, and bugs are expected.

Suggestions and feedback are welcome.

---

**Jarvis — A face to your local LLM.**
