# Quiz Arena — first prototype

## What this prototype does
- Host mode requests microphone access and listens for four assigned pure tones.
- Player mode lets each phone select Player 1–4 and play its assigned tone.
- Host records detections in order and flags detections inside a configurable tie window.
- It does not use network messages to decide who buzzed first.

## Initial tone assignments
- Player 1: 600 Hz
- Player 2: 850 Hz
- Player 3: 1,150 Hz
- Player 4: 1,500 Hz

These are provisional test frequencies. They should be calibrated on the actual phones and in the actual room.

## Important requirements
Microphone access on iPhone Safari requires HTTPS. Opening the HTML file directly, or using an ordinary HTTP address from another phone, will not work for microphone access. The site must be hosted on an HTTPS service. The browser must remain open in the foreground, with the screen awake and microphone permission granted.

For sound-based use, all four player phones must be physically audible to the host phone's microphone. Keep them in the same room, use similar speaker volume, and place them at roughly equal distances from the host.

## Publish it using GitHub Pages (free)
1. Create or sign in to a GitHub account.
2. Create a new public repository named `quiz-arena`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site. It will show an HTTPS address similar to `https://YOUR-USERNAME.github.io/quiz-arena/`.
8. Open that same HTTPS address on all five phones.

## How to use
1. On the four contestant phones, open the site, choose **Player buzzer**, select the assigned player number, and tap **Enable buzzer sound**.
2. On the host iPhone, open the site, choose **Host / Listener**, tap **Start microphone & listen**, and allow microphone access.
3. Tap **Start round**.
4. Contestants tap their own buzzer buttons. The host phone listens and records the detected tones.
5. Tap **End round** when finished; use **Reset** before the next question.

## Known limitations of this prototype
- It is an experimental browser prototype, not a certified competition timing system.
- The microphone records when sound reaches the host phone, not when a player touches their screen. Speaker latency, distance, echoes, room noise and phone audio processing can change the apparent order.
- Very close or simultaneous tones may overlap and be missed or misclassified. The tie warning is only an approximation.
- Some phones apply audio processing even when the app requests it be disabled.
- Keep the host page in the foreground and prevent the phone from locking during play.
- The current detector uses browser audio processing that is suitable for an initial test; it will need calibration and possibly a more advanced audio pipeline after real-device testing.
- This version has no team accounts, scorekeeping, question database, or remote player registration yet.
