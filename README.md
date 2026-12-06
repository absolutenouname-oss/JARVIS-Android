# JARVIS Android

Android shell for the user's local PhoneAI/JARVIS running in Termux.

The APK does not bundle the Qwen GGUF model or llama.cpp; those remain installed in Termux on the phone. The app controls the Termux scripts and displays the local agent UI at http://127.0.0.1:8080.

## Build APK

GitHub Actions workflow: Actions → Build JARVIS APK. The workflow produces a debug APK artifact named `JARVIS-Android-debug-APK` after a successful build.

## Requirements on device

- Termux installed, with `allow-external-apps=true` in `~/.termux/termux.properties`.
- `~/AI/start.sh`, `~/AI/stop.sh`, `~/AI/agent/agent.py`, llama-server and the Qwen GGUF model installed at the paths expected by `start.sh`.
- Grant JARVIS the Termux RUN_COMMAND permission.

Do not commit API keys, access tokens, passwords, or other secrets.