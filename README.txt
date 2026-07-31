NEON CAT'S CRADLE — Hand-Tracked String Art
=============================================

WHAT THIS IS
------------
A single-file HTML/JavaScript app that uses your webcam + MediaPipe Hands
to track both of your hands and draws glowing neon "strings" connecting
your fingertips, like a futuristic digital cat's cradle.

HOW TO RUN IT
-------------
1. Unzip this folder anywhere on your computer.
2. Double-click index.html to open it in Chrome (or Edge/Firefox).
   - Note: some browsers restrict camera access on files opened directly
     via file://. If the camera doesn't start, run a tiny local server
     instead (see below) — this avoids that restriction.
3. Click "Enable Camera" and allow camera permissions when prompted.
4. Hold both hands up in frame. Neon strings will connect matching
   fingertips (thumb-to-thumb, index-to-index, etc.) between your hands.
   Move your hands closer/farther apart to see the strings change
   thickness and glow like elastic bands.

IF THE CAMERA WON'T START (file:// restriction)
-------------------------------------------------
Open a terminal in this folder and run one of these, then visit the
printed local address in your browser:

  Python 3:      python3 -m http.server 8000
  Node (npx):    npx serve .

Then go to: http://localhost:8000

NOTES
-----
- Everything runs locally in your browser. No video or images are
  uploaded anywhere — MediaPipe's hand-tracking model runs entirely
  client-side.
- Requires an internet connection on first load, since p5.js and
  MediaPipe are loaded from CDNs.
- Works best in a well-lit room with both hands clearly visible.

CUSTOMIZING
-----------
Open index.html in any text editor. Useful things to tweak near the
top of the <script> section:
- SMOOTHING: how quickly hand tracking reacts (higher = snappier)
- FINGERTIPS: which landmarks get connected by strings
- gradientColor(): the cyan/magenta/yellow color scheme
- drawElasticString(): sag/wobble physics of the strings
