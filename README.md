# VoxType

Real-time Windows desktop dictation engine and voice assistant built with Python and PyQt6. Combines local speech recognition (`faster-whisper` / `Qwen3-ASR` via ONNX DirectML), Silero VAD silence detection, offline Vosk wake-word triggers, global hotkeys, and direct text injection into active windows.

## Features

- **Pluggable STT Backends**: Supports `faster-whisper` (`ctranslate2`), local `Qwen3-ASR` (DirectML / PyTorch), and optional cloud fallback adapters under `src/core/stt/`.
- **Hands-Free Capture**: Silero VAD ambient noise calibration and automatic silence stop, plus optional offline Vosk wake/stop words.
- **Desktop Integration**: System tray controller, floating PyQt6 overlay HUD, global toggle/push-to-talk hotkeys, clipboard/keystroke text injector, and configurable voice macros.
- **Optional AI Post-Processing**: Refines raw transcripts via configurable LLM backend (`src/core/ai_engine.py`).
- **History & IPC**: Local transcript history viewer and internal IPC event bus (`src/core/ipc_bus.py`).

## Structure

```text
main.py                  # Application entrypoint
data/config.example.json # Example configuration
src/
├── core/                # Audio recorder, VAD, wake-word, STT adapters, AI refiner, history
├── services/            # Global hotkeys, text injector, macros, sound feedback
└── ui/                  # PyQt6 floating widget, mouse HUD, settings, history, tray
```

## Quick Start

Requires Python `3.10+` on Windows.

```bash
git clone https://github.com/T58574/voxtype.git
cd voxtype

python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

cp data/config.example.json data/config.json
python main.py
```

## License

MIT. See [LICENSE](LICENSE).
