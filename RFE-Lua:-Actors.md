# Actors
Lua functions related to the actors.

## Adding an Actor
### `addActor(actorName)`
Adds an actor to the stage using `makeActor()`. Note that it is not necessary to use this function for `boyfriend`, `girlfriend`, or `opponent`.

`actorName` - String value. The name of the actor.
***
## Creating an Actor
### `makeActor(actorName, isPlayer, x, y, alias)`
Makes an extra actor. Especially useful for switching characters.

`actorName` - String value. The name you want to give the new actor.\
`isPlayer` - Bool value. Set to `true` if you want this to be a playable character.\
`x` - Integer value. The x-pos of the actor.\
`y` - Integer value. The y-pos of the actor.\
`alias` - String value. If you'd like to use a different name for the actor, this is where you put it. If not supplied, `actorName` will be used instead.
***
## Changing Actors
Functions used for changing the current actor.
### `changeActor(actorName, newCharacter, addActor, removeOldActor, changeIcon)`
Changes the actor to the new character you choose.

`actorName` - String value. The actor's name.\
`newCharacter` - String value. This is the name of the actor you want to change to.\
`addActor` - Bool value. Used if you didn't already add the actor after making it.\
`removeOldActor` - Bool value. Removes the old actor.\
`changeIcon` - Bool value. Changes the Player 1/2 icon.
***
### `changeTargetActor(actorName, targetActor, changeIcon)`
Not to be confused with `changeActor()`.\
Changes the target actor for a character. Does not remove or add any actors in any way. For example, `changeTargetActor("boyfriend", "girlfriend", true)` will make you sing as girlfriend.

`actorName` - String value. The actor's name.\
`targetActor` - String value. The new target actor.\
`changeIcon` - Bool value. Changes the Player 1/2 icon.
***
## Actor Actions
Now that you have these actors on your stage, what can you do with them?

### `setActorPosition(actorName, x, y)`
Sets an actor's position. So unless you want boyfriend to be in a random place on the stage, you gotta use this one.

`actorName` - String value. The actor's name.\
`x` - Integer value. The x-pos of the actor.\
`y` - Integer value. The y-pos of the actor.
***
### `setActorScale(actorName, x, y)`
Sets an actor's scale. Note that this is **not** the same as `setActorGraphicSize()`.

`actorName` - String value. The actor's name.\
`x` - Integer value. The amount of scaling you want to apply in the x direction.\
`y` - Integer value. The amount of scaling you want to apply in the y direction.
***
### `setActorGraphicSize(actorName, x, y)`
Sets an actor's graphic size. Note that this is **not** the same as `setActorscale()`.

`actorName` - String value. The actor's name.\
`x` - Integer value. X graphic size.\
`y` - Integer value. Y graphic size.
***
### `setActorScrollFactor(actorName, x, y)`
Sets an actor's scroll factor.

`actorName` - String value. The actor's name.\
`x` - Integer value. The amount of x scrolling you want.\
`y` - Integer value. The amount of y scrolling you want.
***
### `setActorOrder(actorName, position)`
Changes the position/ordering of an actor from what it is by default.

`actorName` - String value. The actor's name.\
`position` - Integer value. This is the position you want to set the actor to.
***
### `setActorVisibility(actorName, isVisible)`
Sets an actor's visibility.

`actorName` - String value. The actor's name.\
`isVisible` - Bool value. Set to `false` if you want the actor to be invisible.
***
### `playActorAnimation(actorName, animation, isForced)`
Makes an actor play an animation.

`actorName` - String value. The actor's name.\
`animation` - String value. The name of the animation as it appears in the character `.json` file.\
`isForced` - Bool value. Normally, the game will wait for an animation to finish before playing it again. Set this to `true` to force the animation to play anyway.
***
### `addActorFinishCallback(actorName, callbackName)`
Adds a finishing callback for an actor's animations with the name you choose. Use in conjunction with `actorAnimFinishCallback()` *[see Callbacks page]*.

`actorName` - String value. The actor's name.\
`callbackName` - String value. The name you would like to give to the callback.
***
### `setActorSpeed(actorName, speed)`
Sets an actor's animation speed. For example, Girlfriend has a speed of `2` at certain parts in Fresh.

`actorName` - String value. The actor's name.\
`speed` - Integer value. The rate at which the actor's animations play. `1` is every beat, `2` is every other beat, `4` is every fourth beat, and so on.
***
### `giveActorMidpointX(actorName)`
Gives the X midpoint of an actor.

`actorName` - String value. The actor's name.
***
### `giveActorMidpointY(actorName)`
Gives the Y midpoint of an actor.

`actorName` - String value. The actor's name.
***
### `giveActorWidth(actorName)`
Returns an actor's width.

`actorName` - String value. The actor's name.
***
### `giveActorHeight(actorName)`
Returns an actor's height.

`actorName` - String value. The actor's name.
***
### `giveActorX(actorName)`
Returns an actor's x position.

`actorName` - String value. The actor's name.
***
### `giveActorY(actorName)`
Returns an actor's y position.

`actorName` - String value. The actor's name.
***
### `destroyActor(actorName)` and `killActor(actorName)`
Both will delete an actor. Note that deleting `boyfriend`, `girlfriend`, or `opponent` will crash the game. so uh, dont do that. ~~please~~

`actorName` - String value. The actor's name.