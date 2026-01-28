AIT-CANVAS
Android In Termux – Canvas
Canvas-compatible 2D rendering library for Android (via Termux), powered by Skia (CanvasKit).
✨ What is AIT-CANVAS?
AIT-CANVAS is a JavaScript library that provides a Canvas-like API compatible with the HTML5 Canvas 2D context, designed to work on Android through Termux — without native Node bindings.
The goal is simple:
Write Canvas code once, run it on Android.
🎯 Why AIT-CANVAS?
Popular Canvas libraries (like node-canvas) do not work on Android due to native dependencies.
AIT-CANVAS solves this by:
Using Skia via CanvasKit (WASM)
Avoiding native compilation
Keeping a familiar Canvas API
Working in constrained environments like Termux
✅ Features (v0.1.0 – MVP)
Canvas-compatible API
2D rendering context
PNG image output
No native bindings
Designed for Android + Termux
Supported APIs (v0.1.0)
createCanvas(width, height)
canvas.getContext("2d")
ctx.fillRect()
ctx.strokeRect()
ctx.clearRect()
ctx.fillText()
ctx.drawImage()
canvas.toBuffer() → PNG
⚠️ Advanced features (filters, gradients, shadows) are planned for later versions.
📦 Installation

Bash
npm install ait-canvas
Requires:
Node.js (via Termux)
Android device
No native build tools required
🧪 Basic Example
Js
import { createCanvas } from "ait-canvas"

const canvas = createCanvas(300, 300)
const ctx = canvas.getContext("2d")

ctx.fillStyle = "red"
ctx.fillRect(50, 50, 200, 200)

const buffer = canvas.toBuffer()
require("fs").writeFileSync("output.png", buffer)
🧠 How It Work?

Canvas API (JS)
      ↓
AIT-CANVAS Core
      ↓
CanvasKit (Skia WASM)
      ↓
PNG / Image Output
Core API is pure JavaScript
Rendering is handled by Skia via WebAssembly
Platform-independent design
🏗 Project Structure

ait-canvas/
├─ core/        # Canvas-compatible API
├─ backends/    # Rendering backends (CanvasKit, Web)
├─ examples/    # Usage examples
├─ README.md
└─ package.json
🚧 Project Status
Version: 0.1.0
Status: Experimental / MVP
API may change before v1.0.0
🤝 Contributing
Contributions are welcome, especially:
API compatibility improvements
Performance optimizations
Android/Termux testing
Documentation
This project values clean architecture and clear documentation over rushed features.
📜 License
MIT License
🧭 Roadmap
[ ] Text layout improvements
[ ] Image caching
[ ] High-DPI scaling
[ ] Plugin system
[ ] Additional backends (Web, Node)
🔚 Final Note
AIT-CANVAS is not a replacement for browser Canvas.
It is a Canvas-compatible renderer for Android environments where Canvas is unavailable.
