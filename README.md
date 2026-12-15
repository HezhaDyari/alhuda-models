# Al Huda models

Files downloaded by the Al Huda app on demand.

## ggml-quran-base-q8_0.bin (release `hifz-model-v1`)

Speech recognition for the memorization mode: listens to a recitation on the
phone, offline.

- Model: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran),
  licensed under the Apache License 2.0 (see `LICENSE`).
- Changes: converted to the [whisper.cpp](https://github.com/ggml-org/whisper.cpp)
  ggml format (text context set to 448) and quantized to 8 bits (q8_0).
- Size: 81,768,585 bytes
- SHA-256: `72194195f7d280adebec57acf2c6e01e209484322ec1cec21c275a3c0b1e3d77`
