# Private Anime Generator

A phone-first, local-first animation system designed to be controlled from Android. This folder is an independent prototype alongside the existing Anime Production Studio; it does not replace or modify the current studio.

## Current prototype: 0.1

Open `index.html` in a modern mobile browser. It draws a procedural 2D character and creates idle, walk, run, punch, kick, jump and dodge motion. It can record the canvas as a WebM file using the browser's MediaRecorder API.

This is a real procedural animation prototype, not AI video generation. It uses no API keys, external services, paid credits or third-party runtime libraries.

## Phone-only architecture

- **Android browser:** user interface, prompt/shot direction, preview, playback and export.
- **Local browser engine:** procedural 2D motion, timeline and lightweight compositing.
- **Optional private render node (future):** a computer or self-hosted server reachable through a private VPN such as Tailscale. It will run heavier open-source models and render jobs.
- **Project storage:** browser IndexedDB for lightweight local project data; user-controlled exports/backups for portability.
- **Source code:** GitHub. Do not store private scripts, reference images, voice recordings, credentials or production archives in this public repository.

## Development principles

1. No mandatory paid APIs, subscriptions or credit-based generation.
2. No external AI endpoint by default.
3. Honest capability labels: procedural animation is not presented as AI-generated footage.
4. Preserve the existing Anime Production Studio and integrate through documented interfaces only after testing.
5. Keep remote rendering optional. The phone mode must remain useful without a server.
6. Add heavier models only after measuring device/server requirements and checking model licences.

## Roadmap

- [x] Phone-first procedural motion preview.
- [x] Local WebM recording/export.
- [ ] Save/load animation projects in IndexedDB.
- [ ] Character profiles and reusable visual rigs.
- [ ] Editable keyframe timeline and shot sequencing.
- [ ] Two-character blocking and choreographed action.
- [ ] Dialogue tracks, mouth shapes and audio timing.
- [ ] Optional authenticated private render-node API.
- [ ] Model adapters for compatible open-source image/video workflows.
- [ ] Integrate approved clips and metadata into the main studio.

## Limits

A phone can control the system and run lightweight 2D animation, but it is not a practical host for large diffusion/video models. A private render node requires hardware and electricity; rented GPU servers may cost money and are not part of the free-by-default core. Mobile browsers may pause background tabs, so keep the page open while recording. WebM support depends on the browser.
