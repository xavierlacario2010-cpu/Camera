# Motion Scout

A small browser-based camera app that recognizes common objects and highlights approximate movement in a live camera view.

## Run it

Serve the repository over HTTPS (or from `localhost`) and open the page in a modern browser. For example, from this directory run `python3 -m http.server 8000`, then visit `http://localhost:8000`. Allow camera access when prompted. An internet connection is needed to load TensorFlow.js and the COCO-SSD model from jsDelivr.

## What it does

- Uses the device camera and draws boxes around common objects recognized by COCO-SSD.
- Estimates image-space movement by tracking object centers across frames. The speed shown is pixels per second, not real-world speed.
- Shows a caution cue for recognized cars, trucks, buses, motorcycles, and trains.
- Processes the live video in the browser; this app does not upload or record it.

## Safety and limitations

This is an experimental visual aid, **not a danger detector or safety system**. The model recognizes only a limited set of common object classes, can miss or misidentify objects, and cannot determine intent, distance, actual speed, or whether a situation is dangerous. A clear result never guarantees safety. Do not use this app in place of situational awareness, professional equipment, or emergency services. Keep a safe distance from hazards.
