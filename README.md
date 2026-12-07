# KICK PAD — Camera Motion Arcade Trainer

KICK PAD is a full-screen, browser-based kickboxing arcade workout for phones and laptops.

## Game features

- Full-screen camera view with an immersive perspective arena.
- Floating pads fly toward the player; fast hand movements are used as punch cues.
- Red horizontal obstacles approach; duck or move sideways to avoid them.
- Score, levels, combos-by-score progression, and three lives.
- Difficulty increases as the score rises.
- Camera processing runs locally in the browser. The app does not record or upload camera footage.

## Start

Open the published GitHub Pages site in Safari or Chrome and allow camera access. The site must be served over HTTPS (GitHub Pages is HTTPS).

On iPhone, use Safari and choose **Share → Add to Home Screen** for an app-like full-screen experience. Use the Fullscreen control where the browser supports it.

## Camera and motion tracking

The app uses MediaPipe Pose Landmarker loaded from Google's CDN. An internet connection is required to load the vision library and pose model the first time. Camera frames are processed in the browser; no video is sent to a server by this app.

For best tracking:
- Put the phone on a stable stand, outside your movement area.
- Keep your upper body and both arms visible.
- Use enough light and leave clear space around you.
- Make controlled shadowboxing movements in the air; do not hit the phone, people, or objects.

## Current limitations

This is an early prototype. Punch detection uses hand movement in the camera image, not impact sensing; accuracy depends on lighting, camera angle, and visibility. Duck and sidestep detection uses approximate body-position changes. It is not a certified training or safety system. Stop if you feel pain, dizziness, or discomfort.

## Technology

- One self-contained `index.html` file (HTML, CSS, JavaScript).
- MediaPipe Tasks Vision via CDN for camera pose estimation.
- No account, database, app backend, or video upload.
- GitHub Actions / GitHub Pages deployment.
