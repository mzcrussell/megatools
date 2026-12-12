# AI license review — 2026-12-12

Verified published model-card declarations:
- BiRefNet Lite web export: MIT; https://huggingface.co/clevr-tools/birefnet-lite-web (LICENSE and NOTICE available; retain both).
- FixedSeed BiRefNet Lite Matting: MIT for the BiRefNet files specifically; https://huggingface.co/FixedSeed/lattice-vision (retain LICENSE-BiRefNet-MIT.txt).
- Kokoro-82M-v1.0-ONNX: Apache-2.0; https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX (retain applicable license and notices).

These permissive declarations generally allow commercial use subject to their terms. This is not complete legal clearance. Verify exact revisions, runtime dependencies, voice-specific Piper and Indic model rights, MODNet export and notices before enabling the upgraded AI tools in production.

Launch gates: upload original branding binaries; verify all assets and links; review policies; test all tools; resolve AI dependencies and licenses; publish sitemap and remove noindex only on approved production pages. Keep main unchanged until approval.

## Additional upstream evidence
- MODNet WebNN model card declares Apache-2.0: https://huggingface.co/onnx-community/modnet-webnn . Exact deployed artifact and notices still need matching.
- Indic Tiny TTS Bengali model card explicitly permits commercial use of acoustic weights under CC BY 4.0 with credit to Sulabh Katiyar and AI4Bharat Rasa: https://huggingface.co/sulabhkatiyar/indic-tiny-tts-bengali . Vocos weights MIT; core code MIT; romanised tables CC BY-SA 4.0. Retain upstream LICENSE.md and third-party notices; match the actual deployed revision and browser runtime before clearance.
- Actual V8.0 Indic entry point delegates to ../ai-voice-v2/static/worker.js; inspect that worker and model manifest next. Piper voice-specific clearance remains open.

## Piper voice-specific upstream review (2026-12-12)
Exact filenames identified in test workers. Repository declares MIT, but individual dataset terms differ.
- es_ES-carlfm-x_low.onnx: dataset public domain, trained from scratch; https://huggingface.co/rhasspy/piper-voices/blob/main/es/es_ES/carlfm/x_low/MODEL_CARD . Favorable candidate, pending binary provenance and runtime notices.
- fr_FR-tom-medium.onnx: dataset AGPLv3; https://huggingface.co/rhasspy/piper-voices/blob/main/fr/fr_FR/tom/medium/MODEL_CARD . Hold until obligations assessed; AGPL does not prohibit commercial use.
- de_DE-eva_k-x_low.onnx: dataset license referred to M-AILABS source; https://huggingface.co/rhasspy/piper-voices/blob/main/de/de_DE/eva_k/x_low/MODEL_CARD . Hold pending original terms.
- ar_JO-kareem-medium.onnx: dataset license referred to original repository; https://huggingface.co/rhasspy/piper-voices/blob/main/ar/ar_JO/kareem/medium/MODEL_CARD . Current upstream has retrained model; local binary revision unknown. Hold pending provenance and terms.
All four workers use local Sherpa-ONNX and eSpeak NG assets. Audit exact versions and redistribution/source obligations before publishing. No voice is yet fully cleared. Recommend independent launch of non-AI updates after remaining launch gates; do not migrate advanced AI until cleared.
