# Wavescript models

Model files that [Wavescript](https://github.com/Kryshter) downloads on first start, mirrored here so
the app does not depend on third-party accounts. The files are byte-for-byte copies of the upstream
releases, except the Armenian model, which exists upstream only in Hugging Face format and is converted
here (see Notices). The app checks every download against the size and SHA-256 below and rejects anything else.

Download from the **Releases** page (`models-v1`).

| File | Size | SHA-256 | Upstream | License |
|---|---|---|---|---|
| `ggml-large-v3-turbo.bin` | 1 624 555 275 B | `1fc70f774d38eb169993ac391eea357ef47c88757ef72ee5943879b7e8e2bc69` | OpenAI Whisper large-v3-turbo, ggml format by whisper.cpp: <https://huggingface.co/ggerganov/whisper.cpp> | MIT — [`LICENSE.openai-whisper-MIT`](LICENSE.openai-whisper-MIT), [`LICENSE.whisper.cpp-MIT`](LICENSE.whisper.cpp-MIT) |
| `nemotron-3-diarization-Q8_0.gguf` | 108 541 632 B | `a25f026847d765c8661fd5095c73a0e5f20d310dcb8249c654e3828592a2fc73` | NVIDIA Nemotron-3-Diarization (<https://huggingface.co/nvidia/Nemotron-3-Diarization>), GGUF conversion by Vibe (<https://huggingface.co/vibe-app/nemotron-3-diarization-gguf>) | OpenMDW-1.1 — [`LICENSE.OpenMDW-1.1`](LICENSE.OpenMDW-1.1) |
| `ggml-large-v3-turbo-hy.bin` | 1 624 555 275 B | `5147cc21778b9f8efee45f3d8254d2b23738f055d5da746bcbfc017b5b6fe505` | Whisper large-v3-turbo fine-tuned for Armenian by Movses Movsesyan: <https://huggingface.co/Chillarmo/whisper-large-v3-turbo-armenian>, converted to ggml for Wavescript | Apache-2.0 — [`LICENSE.Apache-2.0`](LICENSE.Apache-2.0) |

## Notices

- Whisper: Copyright (c) 2022 OpenAI. ggml format: Copyright (c) 2023-2026 The ggml authors. Both under the MIT License.
- Nemotron-3-Diarization: the model weights are NVIDIA's, released under the OpenMDW License Agreement, version 1.1; the GGUF file changes only their file format. No other modifications.
- Whisper large-v3-turbo Armenian: the weights are those of `Chillarmo/whisper-large-v3-turbo-armenian` (Copyright (c) Movses Movsesyan, Apache License 2.0), a fine-tune of OpenAI Whisper large-v3-turbo. Modification: the weights were written in float16 into the ggml file `ggml-large-v3-turbo.bin` above, in place of the original turbo weights; that file's header, mel filters and vocabulary are kept, as the two models share the architecture and tokenizer. No other changes.

The files are provided as is, without warranty of any kind; see the license texts.
