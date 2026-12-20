# chibi-runtime (vendored)

This folder contains the tts / yomi parts of
[chibi-runtime](https://github.com/simulacra-inc/chibi-runtime) 0.1.0
(npm package `chibi-runtime@0.1.0`), used by kids-clock to read alarm
phrases aloud in the "mio" voice of chibi-tts. It is only loaded on
devices where the mio voice is selected in the parent page.

- License: Apache-2.0 (see `LICENSE` in this folder). The model weights
  are not in this repository; on first use they are fetched from
  Hugging Face (`simulacra-inc/chibi-tts` and `simulacra-inc/chibi-yomi`
  at the revisions pinned in `js/catalog.mjs`, with size and SHA-256
  checks) and kept in the browser cache. The text being read aloud is
  never sent anywhere.
- Changes from the npm package: only the tts / yomi modules are included
  (no asr / llm). Each `.wasm` file is stored as base64 text
  (`.wasm.b64`) because this repository is updated through a tool that
  only pushes UTF-8 text files; `js/load.mjs` gained
  `initialisedBase64()` to decode it, and `js/tts.mjs` / `js/yomi.mjs`
  use it. All other files are byte-identical to the npm package.
