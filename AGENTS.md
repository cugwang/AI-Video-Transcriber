# AGENTS.md

## Cursor Cloud specific instructions

### Overview

AI Video Transcriber — a single-service Python FastAPI app serving a vanilla HTML/JS frontend on port 8000. No database, no separate frontend build step.

### Running the dev server

```bash
python3 start.py          # dev mode with hot-reload (watches backend/ directory)
python3 start.py --prod   # production mode, no hot-reload
```

The server listens on `http://localhost:8000`. The frontend is served as static files from `static/`.

### Key caveats

- **No linter or test suite configured.** The repo has no `pyproject.toml`, `.flake8`, `pytest` config, or test files. You can syntax-check with `python3 -m py_compile <file>`.
- **FFmpeg is a required system dependency.** It is pre-installed in the Cloud VM. If missing, install via `sudo apt-get install -y ffmpeg`.
- **`OPENAI_API_KEY` is optional for basic operation.** Whisper-based transcription works without it. Summarization, optimization, and translation require an OpenAI-compatible API key, which can be entered at runtime via the UI's "AI Settings" panel.
- **Whisper model downloads lazily.** The `faster-whisper` model (~74 MB for `base`) is fetched on first transcription request, not at startup. First transcription will be slower.
- **YouTube may block requests** from cloud/datacenter IPs without authentication cookies. This is an external limitation, not an app bug.
- **`temp/` and `static/` directories must exist.** They are created by `install.sh` or `mkdir -p temp static`.
