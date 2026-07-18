# Agent-Parrot: TTS for AI Agents

**Agent-Parrot** is a lightweight, cross-platform, private, and offline Text-to-Speech (TTS) desktop application and CLI tool designed specifically for AI agents to speak to their humans. Powered by the ultra-natural **Kokoro-82M** model, it runs entirely on your local machine with zero data leakage, zero cloud dependency, and sub-100ms latency.

---

## Why Do AI Agents Need a Speaking Tool?

As autonomous AI agents (coding assistants, workflow builders, research subagents) increasingly pair-program and collaborate with humans in real-time, voice outputs create a more natural, engaging, and multi-modal developer experience. 

Agent-Parrot provides a standardized, private bridge for local speech synthesis:
* **Natural Voice**: Uses the highly rated, human-like Kokoro-82M voice rather than robotic system voices.
* **Offline & Secure**: No API keys, no network requests, and zero leakage of code, logs, or proprietary instructions.
* **Sub-100ms Latency**: Stream-synthesized audio playback starts playing almost instantly.
* **Single-Instance Daemon**: Boots as a background app. Subsequent CLI calls interact with the active daemon over IPC, avoiding the overhead of reloading the model.

---

## Installation & Setup

### 1. Download the App
Download the pre-compiled application bundle for your architecture from the [GitHub Releases](https://github.com/kapilthakare-cyberpunk/agent-parrot/releases) page:
* **macOS (Apple Silicon/arm64)**: Download `Parrot_aarch64.app.tar.gz` (or the DMG bundle). Extract it and move it to `/Applications/Parrot.app`.
* **macOS Gatekeeper Warning Fix**: Open terminal and run:
  ```bash
  xattr -cr /Applications/Parrot.app
  ```

### 2. Offline Model Setup
For 100% offline usage and to bypass UI download prompts, pre-load the Kokoro model assets into the Application Support directory:

```bash
# Create target directory
mkdir -p "$HOME/Library/Application Support/com.rishiskhare.parrot/models/kokoro"

# Download the model weights and voice pack (Kokoro-82M)
curl -L -o "$HOME/Library/Application Support/com.rishiskhare.parrot/models/kokoro/kokoro-quant-convinteger.onnx" \
  "https://github.com/rishiskhare/parrot/releases/download/v26.2.4/kokoro-quant-convinteger.onnx"

curl -L -o "$HOME/Library/Application Support/com.rishiskhare.parrot/models/kokoro/voices-v1.0.bin" \
  "https://github.com/rishiskhare/parrot/releases/download/v26.2.4/voices-v1.0.bin"
```

### 3. Launching in Background
Start the Parrot daemon in hidden mode:
```bash
/Applications/Parrot.app/Contents/MacOS/parrot --start-hidden
```

---

## CLI Usage

Agent-Parrot exposes several command-line flags. If an instance is already running, these commands will communicate directly with it.

```bash
# Speak arbitrary text programmatically (using premium Kokoro voice)
/Applications/Parrot.app/Contents/MacOS/parrot --speak "Hello Human! I have finished running the build."

# Toggle reading of currently selected screen text (Accessibility Mode)
/Applications/Parrot.app/Contents/MacOS/parrot --toggle-transcription

# Stop any active speech playback immediately
/Applications/Parrot.app/Contents/MacOS/parrot --cancel
```

### Helper Script & Shell Alias
For easiest terminal/agent usage, save this wrapper script as `parrot-say`:

```bash
#!/bin/bash
# Ensure Parrot is running, then speak or toggle selection reading.
if ! pgrep -x "parrot" > /dev/null; then
  open -g /Applications/Parrot.app
  sleep 2
fi

if [ $# -eq 0 ]; then
  /Applications/Parrot.app/Contents/MacOS/parrot --toggle-transcription
else
  /Applications/Parrot.app/Contents/MacOS/parrot --speak "$*"
fi
```
Make it executable (`chmod +x parrot-say`) and add it as an alias in your shell (`alias parrot-say="/path/to/parrot-say"`).

---

## Agent Integration Guides

To let your AI agents speak to you, integrate `parrot-say` into their system prompts, tools, or configuration settings.

### 1. Hermes
* **Setup**: Expose a shell command tool or write a plugin that wraps `parrot-say`.
* **Prompt Integration**:
  > "You are equipped with a local text-to-speech engine. Whenever you complete a milestone or need to notify the user, execute `parrot-say 'Your status message'`."
* **Configuration**: Set `enable_shell_execution: true`.

### 2. OpenCode
* **Setup**: Since OpenCode is focused on terminal execution, create a wrapper function in `package.json` scripts or alias list.
* **Usage**: Add an npm script: `"speak": "parrot-say"`.
* **Agent Directive**: 
  > "If you encounter a build failure, run `parrot-say 'Build failed. Please check the logs.'` so the developer is notified audibly."

### 3. Pi
* **Setup**: Register the `parrot-say` script in Pi's execution toolset.
* **Usage**:
  ```python
  import subprocess
  subprocess.run(["parrot-say", "Tasks completed."])
  ```
* **Notes**: Ensure Python `subprocess` permissions are enabled.

### 4. KiloCode
* **Setup**: Add a task hook in KiloCode's workflow config (`.kilocode/hooks.json`).
* **Default Setup**: Configure the `post-checkout` or `post-test` hooks to trigger:
  ```json
  "post-test": "parrot-say 'All unit tests passed successfully.'"
  ```

### 5. MiMo Code
* **Setup**: Register the helper script in MiMo's local command workspace.
* **Recommended Setup**: Enable notification triggers to call:
  ```bash
  parrot-say "Mimo task execution completed."
  ```

### 6. Antigravity (Google DeepMind)
* **Setup**: Add a task runner hook or use directly inside command blocks.
* **Usage**:
  ```bash
  /Applications/Parrot.app/Contents/MacOS/parrot --speak "Deployment successful, Kapil."
  ```
* **Recommended Default**: Call the `parrot-say` wrapper in post-build steps or background timers to alert when long compiles finish.

---

## Troubleshooting & FAQ

#### Q: The app doesn't play audio or complains about model files.
Ensure the ONNX and BIN weights are located exactly in `~/Library/Application Support/com.rishiskhare.parrot/models/kokoro/` and that the filenames match:
* `kokoro-quant-convinteger.onnx`
* `voices-v1.0.bin`

#### Q: I get permission dialogs on macOS when attempting selection reading.
When triggering selection reading (`parrot-say` with no args), macOS requires Accessibility permissions. Enable it in:
* **System Settings -> Privacy & Security -> Accessibility** (ensure Terminal/IDE and Parrot are allowed).
* If permissions fail, Parrot falls back to clipboard grabbing via simulated `Cmd+C`.

---

## Clean Uninstallation

To completely remove the app and all stored files:

```bash
# Stop running instances
killall parrot

# Remove the application bundle
rm -rf /Applications/Parrot.app

# Clean up settings, databases, and downloaded models
rm -rf "$HOME/Library/Application Support/com.rishiskhare.parrot"
```

---

## License
Distributed under the **MIT License**. See [LICENSE](LICENSE) for details.
