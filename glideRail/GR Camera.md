← Back to [[GlideRail]]

<p align="center">
  <img src="gr-camera.png" width="380" alt="">
</p>

Fly the camera, place keyframes, and play the path as one smooth shot.

## Done
- Free camera: WASD, R/F up and down, Q/E roll, mouse look, Shift speeds up
- F9 toggles between the cursor and flying. F5 adds a keyframe, F6 deletes the last one
- Catmull-Rom spline between keyframes, drawn as a rail in the garage
- Each keyframe has its own time. Length is the sum. New keyframes use the New KF time (5 s by default)
- Smooth eases speed when passing through a keyframe: an easy start on the first, a stop on the last. Without it, speed stays constant
- Play and Cinematic start from the selected keyframe. Cinematic hides the interface. Escape stops playback
- Tiles show the second at which the camera reaches them. Shift changes time by 5 s, Ctrl by 0.1 s
- Undo and redo, 64 steps. The mouse wheel sets flight speed or scrubs the timeline

## Ideas
