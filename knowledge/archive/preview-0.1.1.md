---
generated_by: "OpenAI Codex (GPT-6; exact variant not exposed)"
timestamp: "2026-11-19T22:56:10-06:00"
---
# After Hours release

Goal: publish 0.1.0 with an animated first preview and native screenshots for Time 2 and Round 2.
Agent: OpenAI Codex
Handoff-from: OpenAI Codex
Handoff-type: continuation
Status: public release verified.

Store: https://apps.repebble.com/062c8f6eb79c4a3b86be8c96
Production SHA-256: 031f0727fa65884a008bb957a9c50af90c9a7229db18b0119ff16b4c27a66102

The public download exactly matches the approved PBW. Both selected-device galleries begin with the scene/color GIF and contain four lossless native stills. All ten public media files match the staged bytes. The six covers across this release batch loop at 1.1 seconds per frame. After Hours has eight scene/color frames, Night Drive and Pocket Arcade each have five. Native round previews retain transparent corners without changing interior pixels. Independent media-input review passed. The public pages show version 0.1.0, both model targets, and the saved watchface-specific description.

Proof: release/public-proof.json. Pipeline: execution/prepare_store_media.py then execution/publish_store.py validate, publish, verify using installed Pebble tool authentication. Publication uses a write guard and never retries POST blindly. Gallery order comes from the public UI in .tmp/store/ui-gallery.json. No source repository was pushed during this release.

S.D.G.: Gives Pebble owners a readable after hours clock with an accurate preview before install.
Feynman gap: Public release assets and native emulator behavior are verified. Physical-watch battery life and paired-phone weather remain unverified.

## 2026-11-20 · Brown book correction

Local 0.1.1 draws exposed page faces and a single spine in native C. Pixel comparison limits changes to the book on both screens. Native captures are media/native-book-emery.png and media/native-book-gabbro.png. The production bundle passes host/settings and fixture-exclusion checks.

The local book correction also passed visual review. It is a separate local 0.1.1 build with exposed page faces and one visible spine.
