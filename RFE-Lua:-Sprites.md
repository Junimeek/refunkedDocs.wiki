# Lua Sprites
The page related to sprites.


**Note about sprite order:** For the most part, the sprites will appear in the order in which they appear in the lua script. So for your background layer, the background sprite should be the first thing in the `create()` function.

If you want to place a sprite on a layer that's above the actors, you can place those sprites in `postCreate()` instead. Sprites created later in a song using a function such as `beatHit()` will also make new sprites appear on top.



## The Import-ant function
### `addSprite(spriteName, active)`
Adds a sprite that was created using a sprite creation function, such as `makesprite()` or `makeAnimatedSparrowSprite()`.

`spriteName` - String value. The name of the sprite.\
`active` - Bool value. If your sprite is animated, set this to `true`.


***


## Creating a Simple Sprite
### `makeSprite(spriteName, imagePath, x, y, antialiasing)`
Makes a basic sprite.

`spriteName` - String value. The name of the sprite you want to give.\
`imagePath` - String value. The file path to the image. The path starts at `images/`. Make sure you include `.png` at the end of the path.\
`x` - Integer value. The x-pos of the sprite.\
`y` - Integer value. The y-pos of the sprite.\
`antialiasing` - Bool value. Set to `true` you want dat smoothness 😏 .


***


## Functions for creating an Animated Sprite
Functions for creating a sprite with animation.
***
### `makeAnimatedSparrowSprite(spriteName, imagePath, x, y, antialiasing)`
Makes an animated sprite that is based on an XML file.

`spriteName` - String value. The name of the sprite you want to give.\
`imagePath` - String value. The file path to the spritesheet. Do **not** add `.xml` or `.png` to the end of the path.\
`x` - Integer value. The x-pos of the sprite.\
`y` - Integer value. The y-pos of the sprite.\
`antialiasing` - Bool value. Set to `true` for smoothness.
***
### `makeAnimatedPackerSprite(spriteName, imagePath, x, y, antialiasing)`
Makes an animated sprite that is based on a txt file. An example of this is Spirit in Week 6.

`spriteName` - String value. The name of the sprite you want to give.\
`imagePath` - String value. The file path to the spritesheet. Do **not** add `.txt` or `.png` to the end of the path.\
`x` - Integer value. The x-pos of the sprite.\
`y` - Integer value. The y-pos of the sprite.\
`antialiasing` - Bool value. Set to `true` for smoothness.
***
### `addSpritePrefixAnimation(spriteName, animationLabel, animationName, framerate, isLoop)`
Adds an animation for a sprite by prefix.

`spriteName` - String value. The name of the sprite.\
`animationLabel` - String value. This is just a name you want to give the animation, so it can be literally anything you want, as long as it isn't already used by something else.\
`animationName` - String value. This is the name of the animation as it is called in the XML or txt file.
> In an XML file, this is in the `name="ANIMATION NAME HERE"` string [Example: `BF NOTE DOWN`].
In a txt file, this is the text before the `=` sign [Example: `spirit down_`]. Include the underscore.

`framerate` - Integer value. The FPS the animation should play at. For the most part, people usually use 24.\
`isLoop` - Bool value. Loops the animation if set to `true`.
> Note that if you want an animation to sync with the song beat, make sure this is set to `false`, and use a `playSpriteAnimation()` function inside of `beathit()` insetad.
***
### `addSpriteIndiceAnimation(spriteName, animationLabel, animationName, indices, framerate)`
Makes an animated sprite by indices. An example of this is Girlfriend, whose headbopping animation is split into two different "phases", if you will.

`spriteName` - String value. The name of the sprite you want to give.\
`animationLabel` - String value. This is just a name you want to give the animation, so it can be literally anything you want, as long as it isn't already used by something else.\
`animationName` - String value. This is the name of the animation as it is called in the XML or txt file. For more detail, see `addSpritePrefixAnimation()` above.\
`indices` - This is an array (Example: `[1,2,3,6,7,8]`). This specifies the frames you want to use for an animation.\
`framerate` - Integer value. The FPS the animation should play at.
***
### `playSpriteAnimation(spriteName, animationLabel, isForced)`
Plays a sprite animation.

`spriteName` - String value. The name of the Sprite.\
`animationLabel` - String value. The label given to an animation, as defined in `addSpritePrefixAnimation()`.\
`isForced` - Bool value. Normally, the game will wait for an animation to finish before playing it again. Set this to `true` to force the animation to play anyway.


***


## Sprite Actions
So, now you have all these epic sprites you just created on your stage. Now what can you do with them?
***
### `setSpriteScale(spriteName, x, y)`
Scales a sprite. Note that this is **not** the same as `setSpriteGraphicSize()`.

`spriteName` - String value. The name of the sprite.\
`x` - Integer value. The amount of scaling you want to apply in the x direction.\
`y` - Integer value. The amount of scaling you want to apply in the y direction.
***
### `setSpriteGraphicSize(spriteName, x, y)`
Sets a sprite graphic size. Note that this is **not** the same as `setSpriteScale()`.

`spriteName` - String value. The name of the sprite.\
`x` - Integer value. X graphic size.\
`y` - Integer value. Y graphic size.
***
### `setSpriteScrollFactor(spriteName, x, y)`
Sets a sprite's scroll factor. Note that `boyfriend` and `opponent`'s default scroll factors are `1.0`, and `girlfriend`'s default scroll factor is `0.95`.

`spriteName` - String value. The name of the sprite.\
`x` - Integer value. The amount of x scrolling you want.\
`y` - Integer value. The amount of y scrolling you want.
***
### `setSpritePosition(spriteName, x, y)`
Sets a new position for a sprite.

`spriteName` - String value. The name of the sprite.\
`x` - Integer value. The x-pos of the sprite.\
`y` - Integer value. The y-pos of the sprite.
***
### `setSpriteOrder(spriteName, position)`
Changes the position/ordering of a sprite from what it is by default.

`spriteName` - String value. The name of a sprite.\
`position` - Integer value. This is the position you want to set your sprite to.
***
### `setSpriteVisibility(spriteName, isVisible)`
Sets the visibility of a sprite.

`spriteName` - String value. The name of a sprite.\
`isVisibile` - Bool value. `false` toggles visibility off, and `true` toggles visibility on.
***
### `setSpriteAlpha(spriteName, alpha)`
Sets the alpha of a sprite.

`spriteName` - String value. The name of the sprite.\
`alpha` - Integer value. Can be any number between 0 and 1. `0` is invisible, `0.5` is halfway visible, and `1` is completely visible.
***
### `setSpriteAngle(spriteName, angle)`
Sets the angle of a sprite.\
**Note:** This sets the angle _to_ a specific value, not _by_ a specific amount. Positive is clockwise, and negative is counterclockwise.

`spriteName` - String value. The name of the sprite.\
`angle` - Integer value. The angle in which to set the sprite to. Using numbers that go beyond a 360 degree rotation will cause it to rotate multiple times (Example: going from 0° to 720° will make the sprite rotate twice).
***
### `setSpriteBlendMode(spriteName, mode)`
Sets the blending mode of a sprite.

`spriteName` - String value. The name of the sprite.\
`mode` - String value. The blending mode of the sprite. This can be pretty much any blending mode, so I suggest looking them up and going wild. A few common blending modes are `add`, `multiply`, and `overlay`
***
### `centerSpriteXY(spriteName, x, y)`
Centers a sprite on the x/y axis.

`spriteName` - String value. The name of the sprite.\
`x` - Bool value. Centers on x-axis if `true`.\
`y` - Bool value. Centers on y-axis if `true`.
***
### `flipSpriteXY(spriteName, x, y)`
Flips a sprite's x/y positions.

`spriteName` - String value. The name of the sprite.\
`x` - Bool value. Flips the sprite's x-axis if `true`.\
`y` - Bool value. Flips the sprite's y-axis if `true`.
***
### `giveSpriteMidpointX(spriteName)`
Returns the X midpoint of a sprite.

`spriteName` - String value. The name of the sprite.
***
### `giveSpriteMidpointY(spriteName)`
Returns the Y midpoint of a sprite.

`spriteName` - String value. The name of the sprite.
***
### `giveSpriteWidth(spriteName)`
Returns the sprite's width.

`spriteName` - String value. The name of the sprite.
***
### `giveSpriteHeight(spriteName)`
Returns the sprite's height value.

`spriteName` - String value. The name of the sprite.
***
### `giveSpriteX(spriteName)`
Returns the sprite's x position.

`spriteName` - String value. The name of the sprite.
***
### `giveSpriteY(spriteName)`
Returns the sprite's y position.

`spriteName` - String value. The name of the sprite.
***
### `setSpriteCamera(spriteName, cameraName)`
Sets a sprite's camera.

`spriteName` - String value. The name of the sprite.\
`cameraName` - String value. The name you want to give to the camera.
***
### `makeGraphic(spriteName, width, height, color)`
Makes a graphic on an existing sprite.

`spriteName` - String value. The name of the sprite.\
`width` - Integer value. The width of the graphic.\
`height` - Integer value. The height of the graphic.\
`color` - String value. The color of the graphic. Can be a hex color.
***
### `addSpriteFinishCallback(spriteName, callbackName)`
Adds a finishing callback for sprite animations with the name you choose. Use in conjunction with `spriteAnimFinishCallback()` *[see Callbacks page]*.

`spriteName` - String value. The name of the sprite.\
`callbackName` - String value. The name you want to give to your callback. Can be anything as long as it isn't already used by anything else.
***
### `updateSpriteHitbox(spriteName)`
Updates a sprite's hitbox.

`spriteName` - String value. The name of the sprite.
***
### `removeSprite(spriteName)`
Removes a sprite. A sprite removed with this function can be re-added later by using `addSprite(spriteName)` again.

`spriteName` - String value. The name of the sprite.
***
### `destroySprite(spriteName)` and `killSprite(spriteName)`
One destroys a sprite, and the other kills a sprite. Since they both basically obliterate a sprite from existence, for all intents and purposes they do the same thing.

`spriteName` - String value. The name of the sprite.
***