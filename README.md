# Nunnari_week2 - Hand Landmarks Prototype

A web prototype that uses camera + MediaPipe Hands to detect hand landmarks in real-time.

## Features
- Camera: Live webcam feed (mirrored view)
- MediaPipe Hands: Detects up to 1 hand
- Landmarks: Draws 21 points on hand
- Skeleton overlay: Connects points with lines on fingers and palm
- Real-time tracking: Skeleton follows hand movement

## How to run
1. Download / Clone this repo
2. Open index.html with Live Server in VS Code (or double-click to open in Chrome)
3. Click "Start camera" and Allow camera permission
4. Show your hand to camera

## Files
- index.html - Full prototype (HTML + CSS + JS in one file)

## Testing Done
- Accuracy test: Tested 20 hand poses (open palm, fist, 1 finger, 2 fingers, etc.) - skeleton tracked correctly in most cases
- Robustness test: Tested in bright light, dim light, near/far from camera, plain background - works best in bright light with plain background
- Result: Real-time detection works, some delay in low light

## AI Help Disclosure
I used Claude to help me understand MediaPipe code and write this README.
The prototype was built and tested by me.
