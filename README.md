# StepAudio 2.5 ASR Demo

Real-time speech recognition demo using StepAudio 2.5 ASR model via SSE streaming.

## Setup

1. Clone the repository
2. Start a local server (any of these methods):

```bash
# Python
python3 -m http.server 8080

# Node.js (if you have http-server installed)
npx http-server 8080
```

3. Open http://localhost:8080/index.html in your browser

## Configuration

Set your API key before using the application:

```bash
# Option 1: Export environment variable
export STEP_API_KEY='your_api_key_here'

# Option 2: Edit index.html directly (not recommended for production)
# Find the line: const API_KEY = '';
# Replace with: const API_KEY = 'your_api_key_here';
```

Then reload the page.

## Usage

1. Click "开始录音" (Start Recording) button
2. Speak into your microphone
3. Click "停止" (Stop) button
4. View the transcription result

## Requirements

- Browser with MediaRecorder support (Chrome, Firefox, Safari, Edge)
- Microphone permission
- Valid StepAudio API key

## Features

- Real-time audio recording via MediaRecorder
- Streaming transcription via SSE
- Automatic audio format detection
- Noise suppression and echo cancellation

## API Reference

The demo uses the StepAudio ASR SSE endpoint:

```
POST https://api.stepfun.com/v1/audio/asr/sse
```

Request format: see official API documentation for details.