# 火箭小僵尸 · Zombie Fly

A cute first-person rocket game for kids. Seen from just behind, a little green zombie rides a rocket through a pastel sky, crashes into smiling cartoon planes (they pop into stars and candy) and collects hair clips that end up on its head. One round lasts 60 seconds.

## Controls
- **Camera (AR):** the phone's front camera tracks your face. Move or tilt your head left and the rocket goes left; right and it goes right. A 3-second countdown calibrates "straight ahead" at the start.
- **Finger:** drag left and right anywhere on the screen.
- **Keyboard:** left and right arrow keys (for testing on a computer).

## Run it
It is one static page: `index.html` plus the face-detection files in `mp/` (MediaPipe Face Detection 0.4, Apache-2.0). The camera only works over HTTPS, so host it with GitHub Pages (Settings → Pages → deploy from the `main` branch) and open the Pages link in Safari or Chrome on the phone.
