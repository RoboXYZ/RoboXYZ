# RoboXYZ

**From Computer Use to World Use**

What would a cursor look like in a world where reaching, contact and occlusion matter? RoboXYZ explores how a computer-use agent could perceive and act in 3D. Our first experiment reconstructs the scene around an Astribot S1 as it turns its head and raises both arms.

[Project site](https://roboxyz.github.io/RoboXYZ/) · [Interactive 3D viewer](https://roboxyz.github.io/RoboXYZ/viewer.html) · [Watch the 9-second replay](https://roboxyz.github.io/RoboXYZ/media/roboxyz.mp4)

[![Left, observations with fading spatial memory. Right, the same pose in the complete MuJoCo simulation.](media/poster.jpg)](https://roboxyz.github.io/RoboXYZ/)

## Try the experiment

Open [the viewer](https://roboxyz.github.io/RoboXYZ/viewer.html) in a browser with WebGL 2. For offline use, save [viewer.html](https://raw.githubusercontent.com/RoboXYZ/RoboXYZ/main/viewer.html) locally and open it in your browser. The full replay is embedded in the file (about 38 MB).

1. Drag either view to orbit both cameras. Scroll to zoom.
2. Pause at 5.5 seconds and toggle **空间记忆** (spatial memory). Dim surfaces record what the robot saw earlier.
3. Select a camera to isolate its observations. Hover over the preview to read depth and world coordinates.
4. Toggle **双目估深** to add estimates from the stereo pair. Switch it off to rebuild memory from RGB-D alone.

## How it works

The left view back-projects optical-axis depth from four simulated RGB-D cameras using their intrinsics and forward kinematics. It uses valid samples across the field of view, filters out the robot's own body and refreshes spatial memory on repeated observations. Older points fade with an adjustable half-life. The robot mesh follows the joint trajectory.

The right view shows the full simulation geometry for comparison. Both views share the same camera controls and timing. This is a scripted observation sequence in the TAD sweep environment (seed 0, 72 frames at 8 Hz). Autonomous manipulation and language control remain research goals.

## Credits

The viewer embeds [Three.js](https://github.com/mrdoob/three.js) and a simplified [Astribot S1](https://github.com/Astribot-Dev/astribot_descriptions) model with resized textures. See [third-party notices](NOTICE.md) for attribution and licenses.
