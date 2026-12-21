Pothole Watch
Files that must sit together in one folder: index.html, config.json, and the model file named in config.json.
Host the folder on an HTTPS website (Netlify Drop, GitHub Pages, Vercel). Open the link on your phone, allow camera and location, mount the phone, select Start.

Right now config.json points to best.onnx (potholes only, 640 size).
After training with pothole_watch_training.ipynb, copy the downloaded model.onnx and config.json into this folder, replacing the old config.json. The app then detects potholes and vehicles in one pass.

Dashboard: select Dashboard to see damage analysis, road condition and inspection history. Analyze a photo works when the camera is stopped.
