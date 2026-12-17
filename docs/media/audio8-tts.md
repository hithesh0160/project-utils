# Audio8 TTS (`Edge0-AI/Audio8_TTS`)

[Audio8 TTS](https://github.com/Edge0-AI/Audio8_TTS) is a family of compact, open-weights text-to-speech models (**0.6B** and **0.1B**) built for zero-shot voice cloning, multilingual synthesis, and multiple local deployment targets (PyTorch, ONNX INT8/INT4, native C++ `llama.cpp`/GGUF, and SGLang Omni serving).

Code and 0.6B releases (`Realistic-Air`, `Preview-0.6b`) are **Apache-2.0**; the 0.1B checkpoint and its ONNX INT8 export use **Audio8 Community License v1.0** (royalty-free for commercial entities under US$2M annual revenue).

---

## Summary

- **0.6B Family:**
  - `Edge0/Audio8-TTS-Realistic-Air` — Improved speech realism and prosody across **23 languages** (11 Preview languages + Arabic, Finnish, Hindi, Indonesian, Malay, Norwegian, Portuguese, Russian, Swedish, Thai, Turkish, Vietnamese).
  - `Edge0/Audio8-TTS-Preview-0.6b` — Original 11-language checkpoint with an ONNX INT4 export.
- **0.1B Family:**
  - `Edge0/Audio8-TTS-Preview-0.1b` & `Edge0/audio8-TTS-0.1B-ONNX-INT8` — Compact footprint primarily for Chinese and English, supporting CPU inference, streaming, and local HTTP serving.
- **Four Runtime Paths:**
  - **Python / PyTorch (`audio8_tts_infer.py`):** Single-utterance, zero-shot voice cloning, and JSONL batch inference (plus SFT via `audio8_tts_sft.py`).
  - **Native C++ (`llama.cpp` / GGUF):** Zero-Python/PyTorch/ONNX runtime for Realistic Air using a shared 4-file F32 bundle (3.76 GB total) providing `llama-tts` CLI and `llama-server` HTTP streaming.
  - **ONNX Runtime:** CPU/edge inference (`onnx_runtime/` for 0.6B INT4, `onnx_runtime_0_1b_int8/` for 0.1B INT8).
  - **SGLang Omni Serving:** GPU serving with paged attention, dynamic batching, and an OpenAI-compatible speech API.

---

## Best For

- Self-hosting compact (0.1B–0.6B) zero-shot voice cloning and multilingual TTS on consumer GPUs, CPU (`0.1B` ONNX INT8), or native C++ (`llama.cpp` GGUF) without heavyweight studio UIs.
- High-throughput OpenAI-compatible TTS serving via SGLang Omni.
- Fine-tuning a compact TTS voice model via supervised fine-tuning (`guides/training.md`).

## Avoid When

- You want a turnkey desktop GUI for dubbing, dictation, and managing dozens of voice engines (use `debpalash/voicestudio`).
- You need commercial rights on the **0.1B** model at/above US$2M annual revenue without obtaining a separate commercial license (use the **0.6B** Apache-2.0 models instead).
- You need native Realistic Air ONNX exports (currently no Realistic Air ONNX export; use PyTorch, SGLang, or `llama.cpp`/GGUF).

---

## Setup

### Python / PyTorch Inference (0.6B / 0.1B)

Requires **Python 3.10+** and a CUDA GPU recommended for 0.6B (`3.11+` recommended for 0.1B):

```bash
git clone https://github.com/Edge0-AI/Audio8_TTS.git
cd Audio8_TTS
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Native `llama.cpp` / GGUF Runtime (Realistic Air)

Download the 4-file F32 bundle (3.76 GB) and verify hashes (Python 3.10+ stdlib only):

```bash
hf download Edge0/Audio8-TTS-Realistic-Air \
  --include "llama-cpp/**" --local-dir model/Audio8-TTS-Realistic-Air

python3 -S llama_cpp/converter/convert_audio8_realistic.py \
  --verify-only --output-dir model/Audio8-TTS-Realistic-Air/llama-cpp
```

Prepare and build against pinned `llama.cpp` commit (`d854d98bae598388ecea1ed84396587e5edc326d`) with Git, CMake, Ninja, and a C++17 compiler:

```bash
git clone https://github.com/ggml-org/llama.cpp.git vendor/llama.cpp
git -C vendor/llama.cpp checkout d854d98bae598388ecea1ed84396587e5edc326d
python3 llama_cpp/prepare.py --source vendor/llama.cpp
python3 llama_cpp/prepare.py --source vendor/llama.cpp --verify-only

cmake -S vendor/llama.cpp -B build/audio8-cpu -G Ninja \
  -C llama_cpp/cmake/common.cmake \
  '-DCMAKE_INSTALL_RPATH=$ORIGIN/../lib'
cmake --build build/audio8-cpu --parallel 4 --target llama-tts llama-server
cmake --install build/audio8-cpu --prefix "$PWD/stage/audio8-cpu" --component Audio8Runtime
```

---

## Common Commands

```bash
# Generate without reference voice (Realistic Air 0.6B)
python audio8_tts_infer.py \
  --model Edge0/Audio8-TTS-Realistic-Air \
  --text "Welcome to Audio8 TTS. It is wonderful to hear from you." \
  --output outputs/realistic.wav

# Zero-shot voice cloning (keep segments <= 150 chars for best quality)
python audio8_tts_infer.py \
  --model Edge0/Audio8-TTS-Realistic-Air \
  --text "Welcome to audio8_tts." \
  --reference-audio reference.wav \
  --reference-text "Transcript of the reference recording." \
  --output outputs/clone.wav

# Batch inference from JSONL manifest
python audio8_tts_infer.py \
  --model Edge0/Audio8-TTS-Realistic-Air \
  --input-jsonl data/prompts.jsonl \
  --output-dir outputs/batch \
  --batch-size 2
```

---

## Project Integration

- **Files generated:** Downloaded Hugging Face checkpoints (`model/`), compiled `llama.cpp` runtime (`build/`, `stage/`), and synthesized WAV files (`outputs/`).
- **Files committed:** This tool note and index entries in `README.md` and `MANIFEST.json`.
- **Files ignored:** Model weights, `.venv/`, `build/`, and generated audio outputs.
- **Required docs updates:** `README.md` and `MANIFEST.json`.

---

## Lessons Learned

- Keep input text within **150 characters** per inference call and split longer paragraphs — longer inputs degrade synthesis quality.
- Pass `--model` explicitly (`Edge0/Audio8-TTS-Realistic-Air`, etc.) because scripts default to the older `model/audio8_tts_0_6B_preview/` directory.
- For `llama.cpp`, point `--audio8-model-dir` to the `llama-cpp/` directory containing `audio8-runtime.json`, not its `models/` subfolder; use CPU on macOS (Metal is experimental, and Windows build instructions are marked untested on Windows).
- Verify license split: 0.6B models & repo code are Apache-2.0, while 0.1B uses Audio8 Community License v1.0.

---

## Resources

- **GitHub Repository:** [Edge0-AI/Audio8_TTS](https://github.com/Edge0-AI/Audio8_TTS)
- **Hugging Face Checkpoints:** [Realistic-Air](https://huggingface.co/Edge0/Audio8-TTS-Realistic-Air) · [Preview-0.6b](https://huggingface.co/Edge0/Audio8-TTS-Preview-0.6b) · [Preview-0.1b](https://huggingface.co/Edge0/Audio8-TTS-Preview-0.1b)
- **Guides:** [Inference](https://github.com/Edge0-AI/Audio8_TTS/blob/master/guides/inference.md) · [llama.cpp Runbook](https://github.com/Edge0-AI/Audio8_TTS/blob/master/guides/llama-cpp.md) · [Deployment / SGLang](https://github.com/Edge0-AI/Audio8_TTS/blob/master/guides/deployment.md)
- **License:** Apache-2.0 (code & 0.6B); Audio8 Community License v1.0 (0.1B)

---

## Status

Status: active development (0.6B Realistic Air & 0.1B Preview releases)
Stars: 2.8k on GitHub
License: Apache-2.0 / Audio8 Community License v1.0
