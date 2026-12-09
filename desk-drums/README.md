# Desk Drums (prototype)

Turn your desk into a drum kit. Point your phone's camera down at the desk, tap **Find objects** to label what's on it, give each thing a drum sound, then switch to **Play** and hit things with pencils. The microphone hears *when* you hit; the camera sees *where*.

Open it at `https://dmoliver22.github.io/Second-project/desk-drums/` once GitHub Pages is on for this repo. The camera and mic only work from a real web address (https), not from a file on disk.

Object labels come from YOLOv8n (Ultralytics, GPL-3.0), stored in `yolov8n_web_model/` as half-precision weights split into base64 text files, and run in the browser with TensorFlow.js.
