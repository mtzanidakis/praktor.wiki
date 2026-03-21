# Voice Messages

Praktor supports voice message transcription and voice responses via the OpenAI API. Send voice messages from Telegram in any language — they're automatically transcribed to text before reaching your agents.

## Setup

Add your OpenAI API key to `.env`:

```sh
OPENAI_API_KEY=sk-your-key-here
```

That's it. Voice transcription is enabled automatically when the key is present. Without it, voice messages are delivered as audio files (agents can still transcribe them locally using whisper if nix is enabled).

## Speech-to-Text (STT)

When you send a voice message or video note in Telegram:

1. The gateway downloads the audio from Telegram
2. Sends it to OpenAI Whisper (`whisper-1`) for transcription
3. The agent receives `[Voice message] <transcribed text>` instead of the raw audio file

Language is auto-detected — Greek, English, and 50+ other languages work out of the box.

**Video notes** (round videos) are also transcribed, but the video file is still saved to the agent workspace since it has visual content.

If transcription fails, the voice message falls back to normal file attachment behavior.

## Text-to-Speech (TTS)

Optionally, agents can respond with voice messages. Enable TTS in `config/praktor.yaml`:

```yaml
speech:
  api_key: "${OPENAI_API_KEY}"
  tts_enabled: true
  tts_mode: "voice"       # when to use TTS
  tts_voice: "alloy"      # which voice to use
```

### TTS Modes

| Mode | Behavior |
|------|----------|
| `voice` | Respond with voice only when the user sends a voice message (default) |
| `always` | All agent responses are sent as voice messages |
| `never` | TTS disabled, always respond with text |

### Available Voices

OpenAI TTS voices: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`.

### Limitations

- Responses longer than 4096 characters are sent as text (long audio has poor UX)
- If TTS synthesis fails, the response falls back to text automatically

## Configuration Reference

| Setting | Default | Description |
|---------|---------|-------------|
| `speech.api_key` | _(empty)_ | OpenAI API key. STT/TTS disabled when empty |
| `speech.tts_enabled` | `false` | Enable text-to-speech voice responses |
| `speech.tts_mode` | `voice` | When to use TTS: `voice`, `always`, or `never` |
| `speech.tts_voice` | `alloy` | OpenAI TTS voice name |

Environment variable override: `OPENAI_API_KEY` sets `speech.api_key`.
