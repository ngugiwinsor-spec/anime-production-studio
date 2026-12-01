# Anime Production Studio

A local-first browser workspace for independent anime production. It requires no account, API key, paid API, AI-generation service, subscription or external runtime dependency.

## Run it
Open `index.html` in a modern browser, or publish this folder as a static website. For the best mobile experience, use a current Android Chrome browser. The app is PWA-ready and can cache its shell for offline opening after the first successful visit on a supported HTTPS host.

## Production workspaces
- **Dashboard:** series overview and production readiness.
- **Series Bible:** premise, genre, format, world, history, locations, rules, themes, tone, audience and art direction.
- **Scripts & Episodes:** episode management, synopsis, scene breakdown, screenplay and status.
- **Storyboard:** shot cards with framing, action, camera, composition, duration and reference thumbnails.
- **Animatic Editor:** timed storyboard playback, seek and rough WebM export.
- **Asset Library:** import and organize local reference images, audio and documents.
- **Layout & Camera:** touch-enabled drawing canvas and layout notes; save layouts as assets.
- **Animation Desk:** frame-by-frame raster cels, drawing tools, eraser, undo, layers, onion skin, exposure, playback and per-layer motion keyframes with linear tweening.
- **X-Sheet:** exposure chart and keyframe markers.
- **Audio Studio:** import local audio, schedule cues, edit cue type/start/duration/volume and preview a simple multi-track cue mix.
- **Compositing:** layer visibility and finishing notes.
- **Render & Export:** project JSON archive, PNG sequence ZIP, animation WebM and animatic WebM.
- **Production & QA:** editable production checklist and continuity/delivery review checks.

## Storage
Projects are saved in browser IndexedDB with a localStorage fallback. Use **Backup** regularly. Clearing browser site data, changing devices or using a different browser profile can make local projects unavailable unless you restore a backup. Imported images and audio are embedded in the project archive, so backups can become large.

## Honest limitations
This is an independent 2D production workspace, not a replacement for a full commercial animation package. It does not currently provide skeletal/bone rigging, professional vector cleanup, advanced node-based compositing, automated in-between drawing or audio mastering. Keyframe tweening applies layer position, scale and rotation. Audio cues can be mixed for in-browser preview, but current video exports do not embed the audio mix. MediaRecorder/codec support varies by browser; verify each export by playing it fully.

See [USER_GUIDE.md](./USER_GUIDE.md) for the workflow.
