# Turbo Race — upgraded

## Run locally
1. Install Node.js 18 or newer.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm start`.
5. Open `http://localhost:3000` in your browser.

For online multiplayer, host the server on a public Node.js host and share its URL with friends.

## Added in this update
- Solid collision response for trees, bushes, lamp posts, lakes, and other cars.
- Procedural engine audio with a different tone for each selected car.
- Impact sound effects on scenery and car collisions.
- Mouse-wheel camera zoom (scroll up to zoom in, down to zoom out).
- Procedural asphalt texture, improved tone mapping, soft shadows, and richer scenery.
- Additional roadside bushes.
- A more compact track with deterministic daily route variation. Players joining on the same day get the same layout, so multiplayer remains aligned.

## Controls
- W / Up Arrow: accelerate
- S / Down Arrow: reverse
- A / Left Arrow: steer left
- D / Right Arrow: steer right
- Space: brake
- R: respawn on the track
- Mouse wheel: camera zoom

Sound begins after the first keyboard or mouse interaction because browsers require a user gesture before audio playback.
