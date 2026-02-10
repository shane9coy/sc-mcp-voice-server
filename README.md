<img width="1154" height="752" alt="image (5)" src="https://github.com/user-attachments/assets/a3103237-ba69-4b48-93d5-34b58a4d4fa3" />


# 🎤 MCP Voice Server

**Free, local-first voice for AI coding agents.** Talk to Claude Code, KiloCode, Codex, or any MCP-compatible CLI — powered by Whisper + Kokoro running on your machine. No API keys required. No cloud. No cost.

Need cloud voices? Switch providers on the fly with a single command.

```bash
# In Claude Code chat:
/voice                                    # speak → auto-transcribe (free, local)
/voice --provider elevenlabs              # switch to ElevenLabs mid-conversation
/voice --provider openai --voice shimmer  # or OpenAI
/voice --provider local                   # back to free
```

---

## What This Is

An MCP (Model Context Protocol) server that gives any compatible AI coding agent a voice interface. It handles:

- **Speech-to-Text (STT)** — Whisper transcribes your voice to text
- **Text-to-Speech (TTS)** — Kokoro speaks the agent's responses back to you
- **Voice Activity Detection (VAD)** — Silero VAD auto-detects when you stop talking
- **Provider Switching** — Swap between local and cloud providers at runtime

It runs as a background process spawned automatically by your CLI tool. You never start it manually.

## Why

- macOS dictation is broken and unreliable
- Cloud voice APIs cost money and send your audio to third parties
- Existing voice tools don't integrate with coding agents
- You should be able to talk to your AI pair programmer hands-free

---

## Providers

| Provider | STT | TTS | Cost | Best For |
|----------|-----|-----|------|----------|
| **local** (default) | Whisper | Kokoro | **$0/mo** | Daily use, privacy, offline |
| **elevenlabs** | Whisper* | ElevenLabs API | ~$1.50/mo | Natural voices, remote SSH |
| **openai** | OpenAI Whisper API | OpenAI TTS | ~$0.45/mo | Best STT accuracy |

*\*ElevenLabs mode still uses local Whisper for STT to save money.*

Annual cost with local-first strategy: **$0–18/year**.

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│            MCP Voice Server (auto-spawned)                │
│                                                          │
│  Transport:  stdio (Claude Code)  or  HTTP :9000 (debug) │
│                                                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐         │
│  │   LOCAL     │  │ ELEVENLABS │  │   OPENAI   │         │
│  │ Whisper+    │  │ Whisper+   │  │ OpenAI+    │         │
│  │ Kokoro      │  │ 11Labs TTS │  │ OpenAI TTS │         │
│  └────────────┘  └────────────┘  └────────────┘         │
│         ↕ fallback chain: local → elevenlabs → openai    │
│                                                          │
│  Audio Pipeline:                                         │
│  Mic (sox) → VAD (Silero) → STT → Agent → TTS → Speaker │
└──────────────────────────────────────────────────────────┘
        ↑               ↑               ↑
   Claude Code      KiloCode        Codex / Any MCP Client
```

---

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/shane9coy/sc-mcp-voice-server.git
cd mcp-voice-server

# 2. Install dependencies
bash install.sh

# 3. Add to your AI coding tool (see INSTALL.md for full details)
#    Add to .claude/settings.json:
#    "voice": { "command": "node", "args": ["/path/to/mcp-voice-server/src/index.js"] }

# 4. Make sure Whisper + Kokoro are running
#    Whisper: http://localhost:2022
#    Kokoro:  http://localhost:8880

# 5. Test it
node src/index.js --http
curl http://localhost:9000/api/health
```

**→ See [INSTALL.md](INSTALL.md) for the full step-by-step guide.**

---

## Usage

### With Claude Code

```bash
claude --voice
```

Then in chat:

```
/voice                          # Listen → transcribe → return text
/voice speak "Hello world"      # Speak text aloud
/voice --provider elevenlabs    # Switch to ElevenLabs
/voice --provider local         # Switch back to free
/voice status                   # Show health of all providers
```

### With KiloCode / OpenCode

```bash
kilocode --voice
```

Same `/voice` commands work.

### Standalone (HTTP Mode)

```bash
# Start the HTTP debug server
node src/index.js --http

# Health check
curl http://localhost:9000/api/health

# Speak
curl -X POST http://localhost:9000/api/speak \
  -H 'Content-Type: application/json' \
  -d '{"text": "Voice server online."}'

# Switch provider
curl -X POST http://localhost:9000/api/switch \
  -H 'Content-Type: application/json' \
  -d '{"provider": "elevenlabs"}'

# Listen (records mic, transcribes, returns text)
curl -X POST http://localhost:9000/api/listen
```

### Remote SSH

```bash
# Cloud providers auto-detected when SSH'd
ssh user@remote
voice --provider elevenlabs     # works without local services

# Or tunnel local services through SSH
ssh -L 2022:localhost:2022 -L 8880:localhost:8880 user@remote
voice --provider local          # local Whisper/Kokoro via tunnel
```

---

## MCP Tools

The server exposes 5 tools that any MCP client can call:

| Tool | Description |
|------|-------------|
| `voice_listen` | Record mic → VAD auto-stop → STT → return transcript |
| `voice_speak` | Text → TTS → play audio |
| `voice_switch` | Change provider, model, or voice at runtime |
| `voice_status` | Health check all providers + show current config |
| `voice_detect_intent` | Parse transcript → route to correct agent |

### voice_listen

```json
{
  "max_duration_seconds": 30,
  "language": "en",
  "use_vad": true,
  "model": "base"
}
// Returns: { "transcript": "what you said", "provider": "local", "model": "base" }
```

### voice_speak

```json
{
  "text": "Hello world",
  "voice": "af_heart",
  "model": "kokoro-v0.19"
}
// Returns: { "success": true, "provider": "local", "voice": "af_heart" }
```

### voice_switch

```json
{
  "provider": "elevenlabs",
  "model": "eleven_turbo_v2",
  "voice": "antoni"
}
// Returns: { "success": true, "activeProvider": "elevenlabs", "info": {...} }
```

---

## Configuration

### Config File Location

`~/.voice-mcp/config.json` — created automatically on first run.

### Override Precedence (highest wins)

1. **CLI flags:** `--provider elevenlabs --model eleven_turbo_v2 --voice antoni`
2. **Project config:** `.claude/voice-config.json` or `.opencode/voice-config.json`
3. **User config:** `~/.voice-mcp/config.json`
4. **Built-in defaults**

### Default Config

```json
{
  "defaultProvider": "local",
  "vad": {
    "enabled": true,
    "silenceThresholdMs": 800,
    "speechPadMs": 300
  },
  "audio": {
    "sampleRate": 16000,
    "channels": 1,
    "format": "wav",
    "captureDevice": "default",
    "playbackCommand": "auto"
  },
  "providers": {
    "local": {
      "stt": { "url": "http://localhost:2022/v1/audio/transcriptions", "model": "base" },
      "tts": { "url": "http://localhost:8880/v1/audio/speech", "model": "kokoro-v0.19", "voice": "af_heart" },
      "requiresAuth": false
    },
    "elevenlabs": {
      "stt": { "url": "http://localhost:2022/v1/audio/transcriptions", "model": "base" },
      "tts": { "url": "https://api.elevenlabs.io/v1", "model": "eleven_monolingual_v1", "voice": "rachel" },
      "requiresAuth": true,
      "envKey": "ELEVENLABS_API_KEY"
    },
    "openai": {
      "stt": { "url": "https://api.openai.com/v1/audio/transcriptions", "model": "whisper-1" },
      "tts": { "url": "https://api.openai.com/v1/audio/speech", "model": "tts-1", "voice": "nova" },
      "requiresAuth": true,
      "envKey": "OPENAI_API_KEY"
    }
  },
  "fallbackChain": {
    "local": ["local", "elevenlabs", "openai"],
    "elevenlabs": ["elevenlabs", "local", "openai"],
    "openai": ["openai", "elevenlabs", "local"]
  }
}
```

### Changing Defaults

Edit `~/.voice-mcp/config.json` to change your default model or voice:

```bash
# Example: switch default local Whisper model to "medium" for better accuracy
# Edit ~/.voice-mcp/config.json → providers.local.stt.model = "medium"
```

Or override per-project by creating `.claude/voice-config.json` in your project root.

---

## ElevenLabs Voices

| Voice | ID | Style |
|-------|-----|-------|
| Rachel | `21m00Tcm4TlvDq8ikWAM` | Professional, warm |
| Domi | `AZnzlk1XvdvUBZXUNXHP` | Strong, energetic |
| Bella | `EXAVITQu4vr4xnSDxMaL` | Expressive, warm |
| Antoni | `ErXwobaYp3c4kHULIAXi` | Deep, warm |
| Elli | `MF3mGyEYCHzMOFVexZHj` | Young, bright |
| Josh | `TxGEqnHWrfWFTfGW9XjX` | Deep, narrative |
| Sam | `yoZ06aMxZJJ28mfd3POQ` | Raspy, dynamic |

```bash
/voice --provider elevenlabs --voice antoni
```

---

## OpenAI Voices

Available voices: `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`

Available models: `tts-1` (fast, cheap), `tts-1-hd` (higher quality, 2x cost)

```bash
/voice --provider openai --model tts-1-hd --voice shimmer
```

---

## Project Structure

```
mcp-voice-server/
├── README.md                          ← you are here
├── INSTALL.md                         ← step-by-step install guide
├── LICENSE
├── package.json
├── install.sh                         ← automated dependency installer
├── vad-record.py                      ← Python VAD helper script
├── src/
│   ├── index.js                       ← entry point (stdio MCP or HTTP)
│   ├── mcp-server.js                  ← MCP tool definitions + handlers
│   ├── http-server.js                 ← Express REST API (standalone/debug)
│   ├── config.js                      ← config loader with merge logic
│   ├── providers/
│   │   ├── base-provider.js           ← abstract interface
│   │   ├── local-provider.js          ← Whisper + Kokoro
│   │   ├── elevenlabs-provider.js     ← ElevenLabs API
│   │   └── openai-provider.js         ← OpenAI API
│   ├── audio/
│   │   ├── capture.js                 ← mic recording via sox
│   │   ├── vad.js                     ← Silero VAD integration
│   │   ├── playback.js               ← cross-platform audio playback
│   │   └── convert.js                 ← ffmpeg format conversion
│   └── utils/
│       ├── health.js                  ← service health checks
│       ├── logger.js                  ← structured logging
│       └── errors.js                  ← custom error types
└── tests/
    └── smoke-test.sh                  ← basic integration tests
```

---

## Requirements

| Dependency | Version | Required | Purpose |
|-----------|---------|----------|---------|
| Node.js | >= 18 | ✅ | Server runtime |
| Python 3 | >= 3.9 | ✅ | VAD script |
| sox | any | ✅ | Mic capture |
| ffmpeg | any | ✅ | Audio conversion |
| Whisper server | any | ✅ | Local STT (localhost:2022) |
| Kokoro server | any | ✅ | Local TTS (localhost:8880) |
| torch + silero-vad | any | ✅ | Voice Activity Detection |
| ELEVENLABS_API_KEY | — | ❌ optional | ElevenLabs provider |
| OPENAI_API_KEY | — | ❌ optional | OpenAI provider |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Cannot connect to localhost:2022` | Start your Whisper server |
| `Cannot connect to localhost:8880` | Start your Kokoro server |
| `sox not found` | `brew install sox` (macOS) or `apt install sox` (Linux) |
| `ffmpeg not found` | `brew install ffmpeg` (macOS) or `apt install ffmpeg` (Linux) |
| `ELEVENLABS_API_KEY not set` | `export ELEVENLABS_API_KEY=your-key` in your shell profile |
| `python3 not found` | `brew install python3` |
| `No speech detected` | Check mic permissions + input device in config |
| Voice tools not showing in Claude Code | Check `.claude/settings.json` has the voice MCP entry |
| Provider switch not working | Check API key is set for cloud providers |

---

## Contributing

PRs welcome. The architecture is designed to make adding new providers easy — just extend `BaseProvider` and implement `transcribe()`, `speak()`, and `healthCheck()`.

---

## License

MIT
