# MagicMeeting — language-pack catalog

This repo hosts the **language-pack catalog** for [MagicMeeting](https://github.com/apitlekays/magicmeeting), an on-device, privacy-first meeting transcription app.

The catalog is a single JSON file, [`catalog.json`](./catalog.json), listing the optional **accuracy packs** users can download to improve transcription for specific languages. Each entry is self-describing: the recognizer backend, license, total size, and a pinned list of assets (URL + SHA-256 + byte size) so the app can verify every file it downloads.

## Why a separate public repo

The app fetches this file at `https://raw.githubusercontent.com/apitlekays/magicmeeting-catalog/main/catalog.json`. The main app repo is private, so its raw URLs need auth and can't be read by shipped apps — this small **public** repo is the catalog host instead. It contains no secrets: only pack metadata and *public* Hugging Face download URLs.

## Hybrid: this is the override, not the only copy

MagicMeeting **embeds a copy of this catalog at build time**, so the app works fully offline with the packs it shipped with. It fetches this remote copy on demand (Settings → Languages) and prefers it when reachable — so packs can be added or corrected here **without shipping a new app release**. If this host is ever down, the app falls back to its embedded copy.

## Schema

```jsonc
[
  {
    "id": "ru-gigaam-v3",            // [A-Za-z0-9_-]{1,64}; also the install dir name
    "lang": "ru",                     // primary BCP-47-ish language code
    "covers": ["ru"],                 // every language this pack serves
    "display": "Russian — GigaAM v3",
    "backend": "nemo",                // whisper | sense_voice | paraformer | zipformer | nemo | dolphin
    "license": "MIT",
    "total_bytes": 229343109,
    "assets": [
      { "url": "https://…", "filename": "encoder.onnx", "sha256": "…", "bytes": 224570814 }
    ],
    "notes": "Free-form; why this pack, benchmark deltas, validation status."
  }
]
```

`filename` values follow the app's per-backend convention (transducer/NeMo: `encoder.onnx`/`decoder.onnx`/`joiner.onnx`/`tokens.txt`; single-model CTC: `model.onnx`/`tokens.txt`; Whisper: the three Whisper files). The app rejects any `filename` that isn't a plain, safe basename.

## Updating the catalog

1. Edit `catalog.json` (keep it valid JSON; pin `sha256` and `bytes` for every asset).
2. Commit to `main`. The change is live at the raw URL within minutes.
3. No app release needed — installed apps pick it up on the next catalog fetch.
