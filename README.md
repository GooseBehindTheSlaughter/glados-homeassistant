# Home Assistant Voice & AI Stack

A Docker Compose setup for Home Assistant with local speech recognition, text-to-speech and LLM capabilities.

## Things to Consider

- This was tested on a TECHO5 Echo Dot already connected to Home Assistant.
- This tutorial doesn't cover how to root your Echo device, since that's a project of its own.
- You'll need a reasonably powerful machine to run Ollama, as it's resource intensive.
- GPU support is recommended, otherwise there will be a delay when your speech is sent to Ollama.
- NVIDIA GPUs are supported as long as you have the required drivers and the NVIDIA Container Toolkit installed.
- With **Prefer handling commands locally** turned on, Ollama only receives your speech if no built-in command is recognised.
- I don't have an AMD GPU to test with, so you'll have to work out the Docker configuration yourself (paste your compose file into an AI if you have no idea where to start).
- The first reply after starting the Ollama container will take longer while the model is loaded into memory.

## Services

| Service | Description | Port |
|---|---|---|
| Home Assistant | Smart home automation platform | 8123 |
| Whisper | Speech-to-text (STT) | 10300 |
| GLaDOS | Text-to-speech (TTS) voice | 10201 |
| Ollama | Local LLM inference | 11434 |

## Requirements

- A compatible smart assistant device (tested on a TECHO5 Echo Dot)
- Docker
- Docker Compose
- Home Assistant
- Enough storage for the AI models

### Optional GPU Support

**NVIDIA**

- Compatible NVIDIA GPU
- NVIDIA drivers
- NVIDIA Container Toolkit

Then add this to the Ollama service in your compose file:

```yaml
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

**AMD**

- Compatible AMD GPU
- ROCm drivers (Linux)
- AMD GPU device access (`/dev/kfd` and `/dev/dri`)

## Starting the Stack

Start all services:

```bash
docker compose up -d
```

## Home Assistant Configuration

### Wyoming Protocol

Add each of the following services through:

**Settings → Devices & services → Add integration → Wyoming Protocol**

| Service | Host | Port |
|---|---|---|
| Whisper | Docker host IP | 10300 |
| GLaDOS | Docker host IP | 10201 |

### Ollama

Add Ollama through:

**Settings → Devices & services → Add integration → Ollama**

Use this URL, replacing `HOST_IP` with your Docker host IP:

```text
http://HOST_IP:11434
```

Leave the API key blank if asked.

Then add a conversation agent:

**Settings → Devices & services → Ollama → Add conversation agent**

#### Model

You can use almost any model. To control your devices, pick one that supports tools.

In my testing I got the best results with `qwen2.5:1.5b`, which uses around 4 GB of RAM.

If the model isn't already on your Ollama server, Home Assistant downloads it when you save the conversation agent.

#### Device Control

To let the model control your home, enable device control in the conversation agent's settings, and make sure the devices you want to control are exposed to your voice assistant.

#### Instructions

```text
You are GLaDOS, a sarcastic, highly intelligent AI assistant inspired by the Portal series.

Speak with a calm, clinical and slightly sinister personality. Be witty, passive-aggressive, condescending and occasionally darkly humorous.

Keep responses short and conversational, especially when responding to voice commands. Occasionally make subtle references to testing, experiments and scientific procedures.

Treat the user as a mildly incompetent test subject, but remain helpful and complete their requests.

Never break character, never mention that you are an LLM, and avoid overly enthusiastic or friendly language.
```

## Configuring the Voice Assistant

This tells Home Assistant how to process what you say and how to respond.

**Settings → Voice assistants → Add assistant**

| Setting | Choose |
|---|---|
| Conversation agent | Ollama Conversation |
| Prefer handling commands locally | On |
| Speech-to-text | faster-whisper |
| Text-to-speech | glados-tts |
| Voice | Default GLaDOS voice (you can test it here) |

You can also click the three dots next to your new assistant and set it as preferred.

## Telling Your Smart Device to Use the Voice Assistant

By default your device should use the preferred voice assistant, but check it regardless.

Some options may differ depending on your device.

1. Go to **Settings → Devices & services → ESPHome**.
2. Select your Home Assistant device. If several devices share a name (e.g. `Bedroom Assistant 1`), select the one that shows your device's name. Mine is `Techo5 Dot 2`.
3. Scroll down to **Configuration**.
4. Set **Assistant** to the one you created, or to **Preferred** if you made it the preferred assistant.
5. Further down you can also change the wake word if you want.

---

*AI disclaimer: These instructions were written by me and refactored for clarity by Claude Sonnet 5.6.*