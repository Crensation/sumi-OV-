# Sumi
(source repo is private while i refactor v2, happy to walk through the architecture!)

Local AI VTuber engine built from scratch in **C++17** and **Python**. Uses a custom fine-tuned Llama 3.1 model, ChromaDB vector memory, real-time voice input/output, live stream chat ingestion, and VTube Studio WebSocket integration.

## What it does

* **C++17 / DirectX 11 GUI (Dear ImGui):** Real-time control panel to tweak LLM sampler settings live, inspect debug logs, chat, and monitor Sumi's current mood state.
* **Streaming LLM + TTS:** Streams responses from Ollama (`sumi:latest`) sentence-by-sentence directly into TTS (`port 8002`) for low-latency speech.
* **Long-Term Memory (RAG):** Uses ChromaDB + `nomic-embed-text` (`port 8000`) to store and recall facts across streams.
* **Voice Input (STT) & Auto-Talk:** Listens via `faster-whisper` with voice activity detection (`port 8003`) and chimes in automatically when chat goes quiet.
* **VTube Studio & Live Chat Integration:** Drives VTube Studio movement and expressions via WebSockets (`IXWebSocket`) and reads live Twitch & YouTube chat (`port 8004`).

## Folder Layout

* `src/` — Core C++17 source files (`main.cpp`, `vts_motion.cpp`)
* `hs/` — C++ headers (`brain.h`, `mood.h`, `rag.h`, `tts.h`, `stt.h`, `autotalk.h`, `filter.h`, `memory.h`, `strip.h`, `chat.h`)
* `scripts/` — Background Python services (`rag_server.py`)
* `tts/` — Voice & chat microservices (`tts_server.py`, `stt_server.py`, `chat_server.py`)
* `data/` — Custom `Modelfile` and fine-tuning dataset (`dataset.jsonl`)
* `build.bat` — Windows build script

## Credits

Built using these open-source tools and libraries:

* [Dear ImGui](https://github.com/ocornut/imgui) (GUI)
* [cpp-httplib](https://github.com/yhirose/cpp-httplib), [nlohmann/json](https://github.com/nlohmann/json), & [IXWebSocket](https://github.com/machinezone/IXWebSocket) (C++ HTTP, JSON, & WebSockets)
* [Ollama](https://ollama.com), Meta Llama 3.1 8B, & [nomic-embed-text](https://ollama.com/library/nomic-embed-text)
* [ChromaDB](https://trychroma.com) (Vector DB)
* [faster-whisper](https://github.com/SYSTRAN/faster-whisper) & [sounddevice](https://github.com/spatialaudio/python-sounddevice)
* [FastAPI](https://github.com/fastapi/fastapi) & [Flask](https://github.com/pallets/flask) (Local servers)
