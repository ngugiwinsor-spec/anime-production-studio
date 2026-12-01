# Build Verification Report

Verification run: 1 December 2026

## Automated checks passed

- JavaScript syntax validation with Node.js (`node --check`).
- All 13 workspace routes rendered successfully in Chromium without uncaught page errors.
- Responsive layout checked at 390 px mobile width and 1280 px desktop width; no horizontal page overflow was detected at either tested width.
- Episode creation and selection worked.
- Storyboard shot creation and editing flow worked.
- Pointer drawing, cel saving and frame navigation worked.
- X-sheet rendered saved drawing and keyframe markers.
- Production task completion updated correctly.
- WebM animation export generated a non-empty video file in Chromium.
- PNG sequence export generated a valid ZIP containing PNG frames; archive integrity and PNG file sizes were checked.
- Layer motion keyframe markers appeared at the correct frames.
- A WAV audio file imported, reported its duration and played through the cue-mix controls without JavaScript errors.
- Web app manifest JSON parsed successfully.
- Final source ZIP passed archive integrity validation.

## Not claimed as verified

- Persistence across a full browser restart on a production HTTPS domain was not end-to-end tested in this runtime.
- Performance with very large projects or large media archives has not been stress-tested.
- Export codec behavior varies by device/browser; the tested WebM output should still be reviewed on the target device.
- Final video exports do not include the audio cue mix.
