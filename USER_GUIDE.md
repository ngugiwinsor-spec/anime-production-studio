# Anime Production Studio — Quick Start

## 1. Start a series
1. Open the Dashboard and enter a project title, genre and logline.
2. Open **Series Bible**. Define the world, timeline, locations, rules, themes, tone, audience and visual direction.
3. Open **Scripts & Episodes**. Create episodes, add a synopsis, break the episode into scenes and write the screenplay.

## 2. Build the visual plan
1. Open **Asset Library** and import character designs, backgrounds, props and visual references from your device.
2. Open **Storyboard** and add shots. Describe the shot, framing, duration, action, camera and composition. If you imported reference images, you can assign one to a shot thumbnail while editing it.
3. Open **Animatic Editor** to play the timed storyboard and export a rough WebM animatic in supported browsers.
4. Open **Layout & Camera** to sketch a layout. Save the layout drawing into the Asset Library and keep camera/staging notes with it.

## 3. Animate
1. Open **Animation Desk** and choose the layer you want to draw on.
2. Draw directly on the canvas with touch or a mouse. Use Pen, Line, Rectangle, Ellipse or Eraser.
3. Save the cel. Move to the next frame and draw the next pose. Onion skin helps compare the current drawing with the previous saved cel on that layer.
4. Add layers for separate drawing passes. The playback and WebM renderer composite visible layers.
5. Add motion keyframes on a layer by setting X/Y offset, scale and rotation at different frames. The studio interpolates those values between keys.
6. Preview the saved cels. Use **X-Sheet** to inspect frame exposure and keyframe positions.

## 4. Sound and finishing
1. Open **Audio Studio** and import dialogue, music, ambience or sound effects.
2. Edit each cue's type, start time, duration and volume. Use **Play cue mix** to preview the scheduled cues together; use Stop to end playback.
3. Use **Compositing** to manage layer visibility and record color/effects notes.
4. Use **Production & QA** to track production tasks and continuity/delivery checks.

## 5. Export and protect your work
- **Project JSON backup** stores the complete project data, including imported media and saved drawings. Keep backups somewhere safe.
- **PNG sequence ZIP** exports composited animation frames as individual PNG images in a ZIP archive.
- **Animation WebM** renders the saved animation cels using the browser's MediaRecorder API.
- **Animatic WebM** exports the timed storyboard preview.

## Important notes
- The studio is local-first. Project data is stored in this browser using IndexedDB, with a localStorage fallback. It is not automatically synced between devices or browsers.
- The application has no paid API, no AI generation, no external service dependency and no account requirement.
- Browser codec support varies. WebM export is intended for modern Chromium-based browsers. Check every exported video by playing it from beginning to end.
- Audio cues can be mixed for in-browser preview, but the current WebM animation/animatic exporters do **not** embed the audio mix.
- This is a capable independent 2D production workspace, not a complete commercial studio replacement. It does not include skeletal/bone rigging, professional vector cleanup, advanced node-based compositing, full audio mastering or automated in-between drawing. Keyframe tweening currently applies layer position, scale and rotation.
