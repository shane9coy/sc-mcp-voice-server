# INSTALL.md — Step-by-Step Installation Guide

This guide walks you through every step to get the MCP Voice Server running. Takes about 10 minutes.

---

## Prerequisites

Before you start, make sure you have:

- **macOS** or **Linux** (macOS tested, Linux should work)
- **Node.js >= 18** — check with `node -v`
- **Python 3 >= 3.9** — check with `python3 --version`
- **Homebrew** (macOS) — check with `brew --version`
- **A local Whisper server** running on port 2022
- **A local Kokoro server** running on port 8880

If you don't have Whisper or Kokoro running yet, set those up first — this server talks to them over HTTP.

---

## Step 1: Clone the Repo

```bash
git clone https://github.com/YOUR_USERNAME/mcp-voice-server.git ~/mcp-servers/voice
cd ~/mcp-servers/voice
```

Or if you already have the files somewhere, just `cd` to that directory.

---

## Step 2: Run the Install Script

The install script handles all dependencies in one shot:

```bash
bash install.sh
```

**What it does:**
- Checks Node.js >= 18 and Python 3 are installed
- Installs `sox` and `ffmpeg` via Homebrew (macOS) or apt (Linux)
- Installs Python packages: `torch`, `torchaudio`, `sounddevice`, `numpy`, `silero-vad`
- Runs `npm install` for Node.js dependencies
- Creates the default config at `~/.voice-mcp/config.json`
- Pre-downloads the Silero VAD model so first use is fast
- Verifies everything installed correctly

**Expected output:**

```
╔══════════════════════════════════════╗
║   MCP Voice Server — Installer       ║
╚══════════════════════════════════════╝

[1/7] Checking prerequisites...
  ✓ Node.js v20.11.0
  ✓ Python 3.11.7

[2/7] Installing system dependencies...
  ✓ sox, ffmpeg installed

[3/7] Installing Python VAD dependencies...
  ✓ Silero VAD + sounddevice installed

[4/7] Setting up project directory...
  ✓ Directory structure created

[5/7] Installing Node.js dependencies...
  ✓ Node dependencies installed

[6/7] Setting up configuration...
  ✓ Default config created at ~/.voice-mcp/config.json

[7/7] Verifying installation...
  sox:          ✓
  ffmpeg:       ✓
  node:         ✓ v20.11.0
  python3:      ✓
  MCP SDK:      ✓
  silero-vad:   ✓
  sounddevice:  ✓

╔══════════════════════════════════════╗
║   Installation Complete!             ║
╚══════════════════════════════════════╝
```

If any check shows ✗, fix that dependency before continuing.

---

## Step 3: Set API Keys (Optional)

Cloud providers are optional. If you only want local voice (Whisper + Kokoro), skip this step.

**For ElevenLabs:**
1. Create a free account at https://elevenlabs.io
2. Go to your dashboard → API Keys
3. Copy your key

**For OpenAI:**
1. Go to https://platform.openai.com/api-keys
2. Create a new key

Add them to your shell profile (`~/.zshrc` for macOS, `~/.bashrc` for Linux):

```bash
echo '' >> ~/.zshrc
echo '# MCP Voice Server API Keys' >> ~/.zshrc
echo 'export ELEVENLABS_API_KEY=your-elevenlabs-key-here' >> ~/.zshrc
echo 'export OPENAI_API_KEY=your-openai-key-here' >> ~/.zshrc

# Reload your shell
source ~/.zshrc
```

---

## Step 4: Test the Server

Before integrating with Claude Code, test it standalone:

```bash
# Start the HTTP debug server
node src/index.js --http
```

You should see:

```
[voice-mcp] HTTP server on http://localhost:9000
[voice-mcp] Active provider: local
```

In a **second terminal**, run:

```bash
# Health check — are Whisper and Kokoro reachable?
curl -s http://localhost:9000/api/health | jq

# Test TTS — should play audio through your speakers
curl -X POST http://localhost:9000/api/speak \
  -H 'Content-Type: application/json' \
  -d '{"text": "Voice server is working."}'

# Test provider switch
curl -X POST http://localhost:9000/api/switch \
  -H 'Content-Type: application/json' \
  -d '{"provider": "local"}'
```

If the health check shows Whisper or Kokoro as "down", make sure those services are running.

Stop the test server with `Ctrl+C` when done.

---

## Step 5: Add to Claude Code

Edit your Claude Code settings file. The location depends on whether you have a project-level or global config:

**Project-level** (recommended):
```bash
# In your project root:
nano .claude/settings.json
```

**Global:**
```bash
nano ~/.claude/settings.json
```

Add the voice server to `mcpServers` and the tools to `allowedTools`. **Merge with your existing config — don't overwrite it.**

If your settings.json is empty or doesn't exist yet:

```json
{
  "mcpServers": {
    "voice": {
      "command": "node",
      "args": ["/FULL/PATH/TO/mcp-voice-server/src/index.js"],
      "env": {
        "ELEVENLABS_API_KEY": "${ELEVENLABS_API_KEY}",
        "OPENAI_API_KEY": "${OPENAI_API_KEY}"
      }
    }
  },
  "allowedTools": [
    "mcp__voice__voice_listen",
    "mcp__voice__voice_speak",
    "mcp__voice__voice_switch",
    "mcp__voice__voice_status",
    "mcp__voice__voice_detect_intent"
  ]
}
```

**⚠️ IMPORTANT:** Replace `/FULL/PATH/TO/mcp-voice-server` with the actual absolute path where you cloned the repo. For example: `/Users/yourname/mcp-servers/voice`.

If you already have other MCP servers and tools in settings.json, just add the `"voice"` entry to `mcpServers` and append the 5 tool strings to `allowedTools`.

---

## Step 6: Add to KiloCode / OpenCode (Optional)

Same process as Step 5 but for `.opencode/settings.json`:

```bash
nano .opencode/settings.json
```

Add the same `voice` MCP server entry. The format may vary slightly depending on your OpenCode version — match the existing structure.

---

## Step 7: Create the Slash Command (Optional but Recommended)

Create a voice command reference file so you can use `/voice` in chat:

```bash
mkdir -p .claude/commands

cat > .claude/commands/voice.md << 'EOF'
# Voice Controls

Control the MCP voice server from chat.

## Commands
- `/voice` — Listen → transcribe → return text
- `/voice --provider local` — Switch to local Whisper + Kokoro (free)
- `/voice --provider elevenlabs` — Switch to ElevenLabs
- `/voice --provider elevenlabs --model eleven_turbo_v2 --voice antoni`
- `/voice --provider openai --model tts-1-hd --voice shimmer`
- `/voice --provider auto` — Auto-detect best provider
- `/voice status` — Show health of all providers
- `/voice speak "Hello world"` — Speak text aloud

## Providers
| Provider | Cost | Best For |
|----------|------|----------|
| local (default) | Free | Daily use, offline, privacy |
| elevenlabs | ~$1.50/mo | Natural voices, remote SSH |
| openai | ~$0.45/mo | Best STT accuracy |

## Config
- User defaults: `~/.voice-mcp/config.json`
- Project overrides: `.claude/voice-config.json`
- CLI flags override everything
EOF
```

For KiloCode:

```bash
mkdir -p .opencode/commands
cp .claude/commands/voice.md .opencode/commands/voice.md
```

---

## Step 8: Verify Integration

Restart Claude Code (or KiloCode) and check that the voice tools are available:

```bash
# In Claude Code chat, try:
/voice status
```

You should see output showing the active provider, available providers, and health status.

---

## Step 9: Run the Smoke Tests (Optional)

```bash
cd ~/mcp-servers/voice   # or wherever you cloned to
bash tests/smoke-test.sh
```

This starts the HTTP server, runs health check + provider switch + TTS tests, then cleans up.

---

## You're Done!

Start Claude Code and talk to it:

```bash
claude --voice
```

Or in any Claude Code session, use the voice commands:

```
/voice                              # speak → transcribe
/voice speak "Testing one two three"  # hear the agent respond
/voice --provider elevenlabs          # switch to cloud voice
/voice --provider local               # back to free
```

---

## Post-Install: Customizing

### Change the Default Whisper Model

For better accuracy (slower):

```bash
# Edit ~/.voice-mcp/config.json
# Change providers.local.stt.model from "base" to "medium" or "large-v3"
```

Available models: `tiny` (fastest), `base` (default), `small`, `medium`, `large-v3` (most accurate)

### Change the Default Voice

```bash
# Edit ~/.voice-mcp/config.json

# Local (Kokoro) voices:
# af_heart, af_bella, am_adam, am_michael, bf_emma, bm_george

# ElevenLabs voices:
# rachel, domi, bella, antoni, elli, josh, sam

# OpenAI voices:
# alloy, echo, fable, onyx, nova, shimmer
```

### Per-Project Config

Create `.claude/voice-config.json` (or `.opencode/voice-config.json`) in any project to override settings for just that project:

```json
{
  "defaultProvider": "elevenlabs",
  "providers": {
    "elevenlabs": {
      "tts": { "model": "eleven_turbo_v2", "voice": "antoni" }
    }
  }
}
```

### Auto-Start on Login (macOS)

If you want the HTTP debug server always running:

```bash
cat > ~/Library/LaunchAgents/com.user.voice-mcp.plist << EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.voice-mcp</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>$(pwd)/src/index.js</string>
        <string>--http</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <false/>
</dict>
</plist>
EOF

launchctl load ~/Library/LaunchAgents/com.user.voice-mcp.plist
```

Note: This is only needed for standalone HTTP mode. When used through Claude Code or KiloCode, the MCP server is auto-spawned — no launchd needed.

---

## Uninstalling

```bash
# Remove the project
rm -rf ~/mcp-servers/voice

# Remove config
rm -rf ~/.voice-mcp

# Remove from .claude/settings.json — delete the "voice" entry from mcpServers
# Remove from .opencode/settings.json — same

# Remove slash commands
rm -f .claude/commands/voice.md
rm -f .opencode/commands/voice.md

# Remove launchd service (if you set it up)
launchctl unload ~/Library/LaunchAgents/com.user.voice-mcp.plist 2>/dev/null
rm -f ~/Library/LaunchAgents/com.user.voice-mcp.plist

# Uninstall system deps (optional — other tools may use these)
# brew uninstall sox ffmpeg
```

---

## Troubleshooting

### "Cannot find module '@modelcontextprotocol/sdk'"

```bash
cd ~/mcp-servers/voice   # or your install path
npm install
```

### "sox: command not found"

```bash
brew install sox          # macOS
sudo apt install sox      # Linux
```

### Health check shows Whisper/Kokoro as "down"

Make sure your local services are running:

```bash
# Check Whisper
curl http://localhost:2022/health

# Check Kokoro
curl http://localhost:8880/health
```

### "No speech detected" when using voice_listen

1. Check mic permissions: **System Settings → Privacy → Microphone** (add your terminal)
2. Test mic works: `sox -d -r 16000 -c 1 test.wav trim 0 3` then `afplay test.wav`
3. Check audio input device: `python3 -c "import sounddevice; print(sounddevice.query_devices())"`

### Voice tools don't appear in Claude Code

1. Verify settings.json path is correct — must be an absolute path
2. Restart Claude Code after editing settings.json
3. Check for JSON syntax errors in settings.json

### "ELEVENLABS_API_KEY not set"

```bash
# Check if the key is in your environment
echo $ELEVENLABS_API_KEY

# If empty, add it:
echo 'export ELEVENLABS_API_KEY=your-key-here' >> ~/.zshrc
source ~/.zshrc
```

### Provider fallback isn't working

Check `~/.voice-mcp/config.json` has the `fallbackChain` section. Default:

```json
"fallbackChain": {
  "local": ["local", "elevenlabs", "openai"],
  "elevenlabs": ["elevenlabs", "local", "openai"],
  "openai": ["openai", "elevenlabs", "local"]
}
```
