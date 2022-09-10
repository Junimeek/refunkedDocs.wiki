# Camera controls
insert desc here

***


addToBoyfriendCamFollow(x, y) - Adds to Boyfriend's camFollow x/y position.

addToBoyfriendPosition(x, y) - Adds to Boyfriend's x/y position(s).

addToGirlfriendPosition(x, y) - Adds to Girlfriend's x/y position(s).

addToOpponentCamFollow(x, y) - Adds to the opponent's camFollow x/y position.

addToOpponentPosition(x, y) - Adds to the opponent's x/y position(s).

performCameraAngleTween(tween-name, camera-name, angle, speed, ease-type) - Performs an angle tween on a(n) camera.

performCameraXTween(tween-name, camera-name, x, speed, ease-type) - Performs a tween on the x position of a(n) camera.

performCameraYTween(tween-name, camera-name, y, speed, ease-type) - Performs a tween on the y position of a(n) camera.

performCameraZoom(camera-name, zoom) - Performs a camera zoom by the amount you choose. Does not go into effect until camZooming is enabled.

resetCameraPosition(x, y, snap(bool)) - Removes the positioning set for camFollow by setCameraPosition().

setCameraAngle(camera-name, angle) - Sets the angle of a camera (notes, healthbar, etc.).

setCameraBGColor(camera-name, color) - Sets the background color of a camera.

setCameraPosition(x, y, snap(bool)) - Sets camFollow's position and keeps it there.

setCameraVisibility(camera-name, visible(bool)) - Sets a camera's visibility.

setCameraZooms(camhud-zoom, camgame-zoom) - Sets the zoom amount for the cameras.

setCamPosPosition(x, y) - Sets camPos' positions.

setDefaultCamZoom(zoom) - Sets the default camera zoom.

setMinimumCamZoom(zoom) - Sets the minimum zoom of the camera before it can zoom again.

setOpponentCamFollowPosition(x, y) - Sets camFollow positions for your opponent.

setSpriteCamera(sprite-name, camera-name) - Sets a sprite's camera.

shakeCamera(camera-name, intensity, duration) - Shakes the given camera for set duration with set intensity.