# mimik-models

Public model weights distribution repository for **Mimik (Voice Clone Lab)**.

Model binaries are published exclusively as **GitHub Release assets** (never committed to Git history). Each release includes a pinned `manifest.json` with exact byte sizes, SHA-256 checksums, compatibility metadata, and direct download URLs.

## Available Releases

### `omnivoice-v1.0.0`

- **Model:** OmniVoice (`base Q8_0` + `tokenizer BF16`)
- **Format:** GGUF (uncompressed, for direct memory-mapping / streaming on mobile)
- **Total size:** 1,029,703,168 bytes (~982 MiB / 1.03 GB)
- **Files:**
  - `omnivoice-base-Q8_0.gguf` (656,395,008 bytes)
  - `omnivoice-tokenizer-BF16.gguf` (373,308,160 bytes)
  - `manifest.json`

## Attribution & Licensing

This repository redistributes pre-trained model weights for non-commercial use with attribution. Please respect the upstream licenses of each model:

- **OmniVoice upstream weights:** [`k2-fsa/OmniVoice`](https://huggingface.co/k2-fsa/OmniVoice) — licensed under **[CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/)** (Creative Commons Attribution-NonCommercial 4.0 International).
- **GGUF conversion:** [`Serveurperso/OmniVoice-GGUF`](https://huggingface.co/Serveurperso/OmniVoice-GGUF) — licensed under **CC-BY-NC-4.0**.
- **Inference engine:** [`ServeurpersoCom/omnivoice.cpp`](https://github.com/ServeurpersoCom/omnivoice.cpp) — Apache-2.0.

> **Non-Commercial Notice:** The redistributed OmniVoice weights are subject to **CC-BY-NC-4.0** and may not be used for commercial purposes without appropriate upstream rights.

## Manifest Schema (`schema_version: 1`)

Each release attaches a `manifest.json` (also archived under `manifests/<release_tag>.json` in this repository):

```json
{
  "schema_version": 1,
  "model_id": "omnivoice",
  "display_name": "OmniVoice",
  "version": "1.0.0",
  "release_tag": "omnivoice-v1.0.0",
  "engine_compatibility": {
    "min_engine_version": "1.0.0",
    "format": "gguf"
  },
  "license": "CC-BY-NC-4.0",
  "source": {
    "upstream": "https://huggingface.co/k2-fsa/OmniVoice",
    "conversion": "https://huggingface.co/Serveurperso/OmniVoice-GGUF"
  },
  "total_bytes": 1029703168,
  "files": [
    {
      "name": "omnivoice-base-Q8_0.gguf",
      "role": "base",
      "quantization": "Q8_0",
      "size_bytes": 656395008,
      "sha256": "<hex>",
      "url": "https://github.com/theolm/mimik-models/releases/download/omnivoice-v1.0.0/omnivoice-base-Q8_0.gguf"
    }
  ]
}
```
