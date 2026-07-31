<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=32&duration=3000&pause=1000&color=00FFF7&center=true&vCenter=true&width=600&lines=NEON+CAT'S+CRADLE;Hand-Tracked+String+Art;Powered+by+MediaPipe+%2B+p5.js" alt="Typing animation" />

<br/>

![Runs Locally](https://img.shields.io/badge/runs-locally%20in%20your%20browser-00FFF7?style=for-the-badge&labelColor=05060a)
![No Upload](https://img.shields.io/badge/webcam%20data-never%20leaves%20your%20device-FF00E6?style=for-the-badge&labelColor=05060a)
![Tech](https://img.shields.io/badge/built%20with-MediaPipe%20%7C%20p5.js-FFF700?style=for-the-badge&labelColor=05060a)

<br/>

<img src="https://media.giphy.com/media/xT0xeuOy2Fcl9vDGiA/giphy.gif" width="420" alt="hand tracking style animation placeholder" />

<sub>▲ replace this with your own screen recording — see <a href="#-record-your-own-demo-gif">Record Your Own Demo GIF</a> below</sub>

</div>

<br/>

## ✨ What This Is

A single-file HTML/JavaScript app that turns your webcam into a **digital cat's cradle**. It tracks both of your hands in real time and draws glowing neon strings between matching fingertips — like light-up string art that moves with you.

```
   👋 LEFT HAND                              RIGHT HAND 👋
   ┌───┐                                        ┌───┐
   │ • │╌╌╌╌╌╌╌╌╌╌╌╌ cyan → magenta → yellow ╌╌╌╌│ • │
   │ • │═══════════════════════════════════════│ • │
   │ • │╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌│ • │
   └───┘         strings sag + glow             └───┘
```

<br/>

## 🚀 Quick Start

<table>
<tr>
<td width="40" align="center">1️⃣</td>
<td>Unzip this folder anywhere on your computer</td>
</tr>
<tr>
<td align="center">2️⃣</td>
<td>Double-click <code>index.html</code> to open it in Chrome / Edge / Firefox</td>
</tr>
<tr>
<td align="center">3️⃣</td>
<td>Click <strong>Enable Camera</strong> and allow camera permissions</td>
</tr>
<tr>
<td align="center">4️⃣</td>
<td>Hold both hands up in frame and watch the strings connect ✨</td>
</tr>
</table>

<br/>

## 🖥️ If the Camera Won't Start

Some browsers restrict camera access on files opened directly via `file://`. If nothing happens after clicking **Enable Camera**, serve the folder locally instead:

```bash
# Option A — Python 3
python3 -m http.server 8000

# Option B — Node
npx serve .
```

Then open **http://localhost:8000** in your browser.

<br/>

## 🎛️ Customizing

Open `index.html` in any text editor. Everything lives in one `<script>` block near the bottom — here's what's fun to tweak:

| What | Where | Effect |
|---|---|---|
| `SMOOTHING` | top of script | Higher = snappier tracking, lower = smoother/floatier |
| `FINGERTIPS` | top of script | Which landmarks get connected by strings |
| `gradientColor()` | mid script | The cyan → magenta → yellow color scheme |
| `drawElasticString()` | mid script | Sag, wobble, and "elastic" physics of the strings |

<br/>

## 🎬 Record Your Own Demo GIF

Want to replace the placeholder GIF at the top of this file with a real recording of yourself using it?

1. Run the app and get your hands moving in frame
2. Use your OS's built-in screen recorder:
   - **Windows:** `Win + Alt + R` (Xbox Game Bar)
   - **Mac:** `Cmd + Shift + 5`
3. Convert the recording to a GIF with a free tool like [ezgif.com](https://ezgif.com/video-to-gif)
4. Drop the `.gif` file into this folder and update the `<img src="...">` near the top of this README to point to it, e.g.:
   ```html
   <img src="demo.gif" width="420" alt="Neon Cat's Cradle demo" />
   ```

<br/>

## 🔒 Privacy

Everything runs **entirely in your browser**. Your webcam feed and hand-tracking data never get uploaded anywhere — MediaPipe's model runs fully client-side. An internet connection is only needed once, to load p5.js and MediaPipe from their CDNs.

<br/>

<div align="center">
<sub>Made with glowing strings, elastic sag physics, and way too much fun with gradients 🌈</sub>
</div>
