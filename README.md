<div align="center">

<h1>✋ AirDrawer</h1>

<p><strong>Draw in the air with your bare hands.</strong><br/>
A gesture-powered, neon-lit drawing canvas that uses your webcam and AI hand tracking — no mouse, no stylus, just your hands.</p>

<img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/MediaPipe-Hands-FF6D00?style=for-the-badge&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/Framer_Motion-12-DD0031?style=for-the-badge&logo=framer&logoColor=white"/>
<img src="https://img.shields.io/badge/Three.js-0.183-black?style=for-the-badge&logo=three.js&logoColor=white"/>

</div>

---

## ✨ What is AirDrawer?

**AirDrawer** is an AI-powered, browser-based drawing application where you literally draw in the air. It uses **Google MediaPipe Hands** to track your hand landmarks in real time via your webcam, translating natural gestures into vivid neon strokes on a canvas — with support for moving, scaling, and rotating drawn strokes using your non-dominant hand.

No installation. No hardware. Just your hands and a browser.

---

## 🎯 Features

| Feature | Description |
|---|---|
| ✍️ **Air Drawing** | Point your index finger to draw glowing neon strokes |
| 🧹 **Pinch Eraser** | Pinch (thumb + index) to erase nearby strokes |
| ✊ **Fist to Clear** | Make a fist to wipe the entire canvas |
| ✌️ **Move Stroke** | Use your left hand with two fingers to select & drag strokes |
| 🤏 **Scale Stroke** | Pinch with your left hand to shrink/grow a stroke |
| 🖐️ **Rotate Stroke** | Open palm + wrist twist to rotate the selected stroke |
| 🎨 **6 Neon Colors** | Cyan, Pink, Yellow, Green, Red, White |
| 💾 **Save as PNG** | Download your artwork with one click |
| ↩️ **Undo / Redo** | Full undo/redo stroke history |
| 📷 **Toggle Camera** | Show or hide the webcam feed overlay |
| 💡 **Glow Intensity** | Adjust the neon glow intensity of brush strokes |
| 🔔 **Real-time Mode HUD** | Floating badge shows your current gesture mode live |

---

## 🖐️ Gesture Guide

### ✋ Right Hand — Drawing

| Gesture | Action |
|---|---|
| ☝️ **Index finger up** | Draw glowing strokes |
| 🤏 **Pinch** (thumb + index close) | Erase nearby strokes |
| ✊ **Fist** | Clear the entire canvas |

### 🤚 Left Hand — Control

| Gesture | Action |
|---|---|
| ✌️ **Two fingers up** | Select & move the nearest stroke |
| 🤏 **Pinch + spread/close** | Scale the selected stroke |
| 🖐️ **Open palm + wrist twist** | Rotate the selected stroke |

### 💡 Tips

- With only **one hand**, it's automatically treated as the draw hand.
- When you **release a rotation**, it snaps to the nearest 45°.
- When you **release a move**, strokes drift slightly with inertia.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 19** | UI components and state management |
| **Vite 8** | Ultra-fast development build tool |
| **MediaPipe Hands** | Real-time AI hand landmark detection |
| **Three.js** | 3D math utilities for transforms |
| **Framer Motion** | Smooth UI animations and transitions |
| **Lucide React** | Crisp icon library |
| **Canvas API** | Drawing, glow effects, stroke rendering |

---

## 📁 Project Structure

```
AirDrawer/
├── src/
│   ├── App.jsx                  # Root app — ties all modules together
│   ├── components/
│   │   ├── CameraView.jsx       # Webcam feed + MediaPipe setup
│   │   ├── ControlPanel.jsx     # Settings sidebar (color, brush, actions)
│   │   ├── DrawingCanvas.jsx    # Canvas renderer and gesture handler
│   │   └── HelpPanel.jsx        # Gesture guide modal
│   ├── modules/
│   │   ├── drawingEngine.js     # Stroke rendering with glow FX
│   │   ├── gestureController.js # Primary hand gesture detection
│   │   ├── gestureInterpreter.js# Dual-hand role assignment & smoothing
│   │   ├── handTracking.js      # MediaPipe initialization
│   │   ├── interactionEngine.js # Stroke hit-testing
│   │   ├── strokeManager.js     # Undo/redo stroke history
│   │   └── transformEngine.js   # Move, scale, rotate transforms
│   └── index.css                # Global styles
├── public/                      # Static assets
├── index.html                   # App entry point
├── vite.config.js
└── package.json
```

---

## 🚀 Getting Started

### 🌐 Live Demo
You can try the live version of AirDrawer here: **[airdrawer-ten.vercel.app](https://airdrawer-ten.vercel.app/)**

### 🛠️ Prerequisites
- Node.js `>=18`
- A modern browser with webcam access (Chrome recommended)
- **HTTPS or localhost** required for webcam API

### 💻 Installation

```bash
# Clone the repository
git clone https://github.com/ZIYA8909/AIRDRAWER.git

# Navigate into the project
cd AIRDRAWER

# Install dependencies
npm install

# Start the development server
npm run dev
```

Then open **http://localhost:5173** in your browser and allow webcam access when prompted.

### Build for Production

```bash
npm run build
npm run preview
```

---

## 🎨 How to Use

1. **Open the app** — allow camera access when your browser asks.
2. **Raise your right hand** — the "Raise your hand to start drawing" message will disappear.
3. **Point your index finger** upward and move your hand across the screen to draw.
4. **Pinch** (bring thumb and index together) to erase nearby strokes.
5. **Raise your left hand** with two fingers to select and drag strokes around.
6. Use the **Control Panel** on the right to change colors, brush size, undo/redo, save, or clear.

---

## 📸 Preview

> **Neon Cyan strokes glowing on a dark canvas, with real-time fingertip indicators and a floating gesture mode HUD.**

---

## 🔒 Privacy

AirDrawer processes all camera data **entirely in your browser** — no video frames are ever uploaded or sent to any server. Your camera feed is used only for real-time local hand tracking via MediaPipe.

---

## 📄 License

This project is open source. Feel free to fork, contribute, and build upon it.

---

<div align="center">

Built with ❤️ by **Ziya Khan**

[![GitHub](https://img.shields.io/badge/GitHub-ZIYA8909-181717?style=for-the-badge&logo=github)](https://github.com/ZIYA8909)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ziya_Khan-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/ziyakhan)

</div>
