# AI Media Studio

A single-file, zero-dependency web chatbot powered by **Ollama** with built-in **streaming chat**, **AI image generation**, and **AI video generation**.

## Features

- **Streaming Chat:** Real-time responses from your Ollama endpoint via `/api/chat` with Markdown rendering and conversation memory.
- **Image Generation:** Uses your configured Ollama model to expand prompts into detailed visual descriptions, then renders `1024×1024` images via Pollinations.ai with one-click download.
- **Video Generation:** Creates a 3-scene storyboard, generates high-res scene frames, and renders a downloadable `.webm` video directly in the browser using HTML5 Canvas + `MediaRecorder` (with Ken Burns pan/zoom, crossfades, and captions).
- **Slash Commands & Modes:** Switch between **Chat**, **Generate Image**, and **Generate Video** modes, or type `/image <prompt>` and `/video <prompt>` directly in chat.
- **Configurable Settings:** Update your Ollama endpoint URL, model name, and system prompt from the UI (persisted in `localStorage`) with a built-in connection test.
- **Single-File Architecture:** Pure HTML, CSS, and vanilla JavaScript — no build tools, frameworks, or backend server required.

## Quick Start

1. Download or clone this repository.
2. Open the HTML file directly in any modern browser (Chrome, Edge, Firefox, Brave).
3. Click **Settings** in the top-right corner to set your Ollama endpoint and model name.

## Usage

- **Chat:** Type any message and press `Enter` (`Shift + Enter` for a new line).
- **Generate an Image:** Click **Generate Image** or type `/image <your prompt>`.
- **Generate a Video:** Click **Generate Video** or type `/video <your prompt>`.

## Troubleshooting (CORS)

Because this app runs directly in the browser and calls your Ollama API, start your Ollama server with CORS enabled:

```bash
OLLAMA_ORIGINS="*" ollama serve
