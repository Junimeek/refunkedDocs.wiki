# Lua Sprites
The page related to sprites.


**Note about sprite order:** For the most part, the sprites will appear in the order in which they appear in the lua script. So for your background layer, the background sprite should be the first thing in the `create()` function.

If you want to place a sprite on a layer that's above the actors, you can place those sprites in `postCreate()` instead.



## Functions for All Sprites
Functions that are used for any sprite, regardless of whether it is animated or not.

***
### `addSprite(spriteName, active)`
Adds a sprite that was created using a sprite creation function, such as `makesprite()` or `makeAnimatedSparrowSprite()`.

`spriteName` - String value. The name of the sprite.\
`active` - Bool value. If your sprite is animated, set this to `true`.
***
### `setSpriteScale(spriteName, x, y)`
Scales a sprite. Note that this is **not** the same as `setSpriteGraphicSize()`.

`spriteName` - String value. The name of the sprite.\
`x` - Integer value. The amount of scaling you want to apply in the x direction.\
`y` - Integer value. The amount of scaling you want to apply in the y direction.
***
### `setSpriteGraphicSize(spriteName, x, y)`
Sets a sprite graphic size. Note that this is **not** the same as `setSpriteScale()`.

`spriteName` - String value. The name of the sprite.
`x` - Integer value. X graphic size.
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
### `setSpriteVisibility(spriteName, isVisible)`
Sets the visibility of a sprite.

`spriteName` - String value. The name of a sprite.\
`isVisibile` - Bool value. `false` toggles visibility off, and `true` toggles visibility on.
***
### `setSpriteOrder(spriteName, position)`
Changes the position/ordering of a sprite from what it is by default.

`spriteName` - String value. The name of a sprite.\
`position` - Integer value. This is the position you want to set your sprite to.


***


## Functions for creating a Simple Sprite
Functions for creating a sprite with no animation.
***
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
`animationLabel` - String value. This is just a name you want to give the animation, so it can be literally anything you want.\
`animationName` - String value. This is the name of the animation as it is called in the XML or txt file.\
> In an XML file, this is in the `name="ANIMATION NAME HERE"` string [Example: `BF NOTE DOWN`].
In a txt file, this is the text before the `=` sign [Example: `spirit down_`]. Include the underscore.

`framerate` - Integer value. The FPS the animation should play at. For the most part, people usually use 24.\
`isLoop` - Bool value. Loops the animation if set to `true`.
> Note that if you want an animation to sync with the song beat, make sure this is set to `false`, and use a `playSpriteAnimation()` function inside of `beathit()` insetad.
***
### `playSpriteAnimation(spriteName, animationLabel, isForced)`
Plays a sprite animation.

`spriteName` - String value. The name of the Sprite.\
`animationLabel` - String value. The label given to an animation, as defined in `addSpritePrefixAnimation()`.\
`isForced` - Bool value. Normally, the game will wait for an animation to finish before playing it again. Set this to `true` to force the animation to play anyway.


***

this stuff down here is just copy-pasted from `LuaReference.txt`, included in the `resources` folder in RFE. **pay no attention to this, as this page is still incomplete...**

addSpriteFinishCallback(sprite-name, callback-name) - Adds a finishing callback for sprite animations with the name you choose.

addSpriteIndiceAnimation(sprite-name, label-for-animation, animation-name, indice-list(array), framerate) - Adds an animation for a sprite by indices. Characters such as GF uses these.

centerSpriteXY(sprite-name, x(bool), y(bool)) - Centers a sprite on the x/y axis.

flipSpriteXY(sprite-name, x, y) - Flips a sprite's x/y positions.

giveSpriteHeight(sprite-name) - Returns a sprite's height.

giveSpriteMidpointX(sprite-name) - Gives the X midpoint of a sprite.

giveSpriteMidpointY(sprite-name) - Gives the Y midpoint of a sprite.

giveSpriteWidth(sprite-name) - Returns a sprite's width.

killSprite(sprite-name) - Kills a sprite.

makeGraphic(sprite-name, width, height, color) - Makes a graphic on an existing sprite.

removeSprite(sprite-name) - Removes a sprite.

setSpriteAlpha(sprite-name, alpha) - Sets the alpha of a sprite.

setSpriteAngle(sprite-name, angle) - Sets the angle of a sprite.

setSpriteBlendMode(sprite-name, blend-mode) - Sets the blend mode of a sprite.

setSpriteCamera(sprite-name, camera-name) - Sets a sprite's camera.

updateSpriteHitbox(sprite-name) - Updates a sprite's hitbox.