# YOLO26 WebGPU Hand-Gradient Demo (Project Doc)

## High-Level Overview
We will build a Gradio app that uses **YOLO26 hand keypoints** for gesture and continuous control, plus a **lightweight person-segmentation model** to keep the user visible while the **background becomes a smooth, animated gradient with subtle noise**. The demo will be webcam-first: you see yourself clearly, and your hand gestures control the background palette and dynamics in real time.

## V1 Core Experience
- **Live webcam preview** with your body preserved via segmentation.
- **Background replacement**: smooth gradient + subtle animated noise behind the segmented subject.
- **Two-hand gradient mixer**:
  - Left hand controls hue A, right hand controls hue B.
  - Distance between hands controls gradient angle/strength.
- **3 gestures**:
  - **Open palm**: select base palette (cool/warm/neon).
  - **Pinch**: continuous adjustment for brightness/saturation.
  - **Fist**: lock/unlock palette or toggle palette bank.

## Models & Inference
- **Hand keypoints**: YOLO26 hand pose model (WebGPU) for 21 keypoints per hand.
- **Segmentation**: lightweight person/selfie segmentation model (also WebGPU). This is separate from hand pose and is required for clean background replacement.
- **Smoothing**: temporal smoothing of keypoints to reduce jitter.

## UI/UX (Gradio)
- Single-page app with:
  - Live preview
  - Status badges (FPS, detected hands, active palette)
  - A small control panel for tuning sensitivity and toggling debug overlays (keypoints + mask).
- Mobile-friendly layout.

## High-Level Worklist (What We Need To Do)
1. **Confirm model choices** and load paths for YOLO26 hand keypoints + segmentation.
2. **Build the inference pipeline** (WebGPU inference, capture -> keypoints -> segmentation -> compositing).
3. **Gesture detection** (open palm, pinch, fist) with robust thresholds and hysteresis.
4. **Continuous controls** (map keypoint geometry to hue, brightness, gradient angle).
5. **Background renderer** (gradient + animated noise).
6. **Compositing** (apply segmentation mask; render background behind subject).
7. **Gradio UI** (live video stream + controls + overlays).
8. **Performance & stability** (FPS target, smoothing, failover when hands not detected).
9. **Documentation** (usage, dependencies, known limitations, demo GIF).

## V1 Success Criteria
- Smooth 15–30 FPS on a modern laptop GPU.
- Stable gesture detection with minimal flicker.
- Background changes are clearly driven by hands and feel responsive.

## Extension Ideas Beyond V1
- **Multiple modes**: “Gradient”, “Neon”, “Aurora”, “Pixelate”, “Blurred webcam”.
- **Scene switcher**: gesture-based switching among modes or palettes.
- **Hand-driven spotlight**: radial light follows palm center.
- **AR paint**: index-finger trails painted on background.
- **Portal cutout**: hand region reveals webcam feed.
- **Motion-reactive noise**: hand velocity drives turbulence amplitude.
- **Background presets**: switch between user-saved palette sets.
- **Dual-user** (two people in frame) with separate palettes.
- **Audio-reactive layer** driven by mic input.

## Risks / Open Questions
- WebGPU model compatibility and runtime availability in the target environment.
- Segmentation quality vs. performance tradeoffs.
- Gesture robustness under low light or partial occlusion.

## Next Step
If this scope looks right, I’ll draft the **PRD** and then a **detailed implementation plan** (phases, tasks, milestones).
