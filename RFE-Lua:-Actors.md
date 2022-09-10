# Actors
this is the actor help

***

addActor(actor-name) - Adds a create actor to PlayState.

addActorFinishCallback(actor-name, callback-name) - Adds a finishing callback for an actor's animations with the name you choose.

changeActor(actor-name, new-character, add-actor, remove-old-actor, change-icon) - Changes the actor to the new character you choose.

changeTargetActor(actor-name, target-actor, change-icon) - Changes the target actor for a character. Does not remove or add any actors in any way.

destroyActor(actor) - Destroys an actor.

giveActorHeight(actor-name) - Returns an actor's height.

giveActorMidpointX(actor-name) - Gives the X midpoint of an actor.

giveActorMidpointY(actor-name) - Gives the Y midpoint of an actor.

giveActorWidth(actor-name) - Returns an actor's width.

giveActorX(actor-name) - Returns an actor's x position.

giveActorY(actor-name) - Returns an actor's Y position.

giveActorX(sprite-name) - Returns a sprite's x position.

giveActorY(sprite-name) - Returns a sprite's Y position.

killActor(actor-name) - Kills an actor.

makeActor(actor-name, isPlayer, x, y, alias) - Makes an extra actor. Useful for switching characters. The alias is what you'll use to do things with, if you supply it, otherwise, actor name is used.

playActorAnimation(actor-name, animation, forced(bool)) - Makes an actor (bf, gf, or opponent) play an animation.

setActorGraphicSize(sprite-name, x, y) - Sets an actor's graphic size (NOT the same as scale).

setActorOrder(actor-name, position) - Sets the position/ordering of an actor.

setActorPosition(actor-name, x, y) - Sets an actor's position.

setActorScale(actor-name, x, y) - Sets an actor's scale (NOT the same as graphic size).

setActorScrollFactor(actor-name, x, y) - Sets an actor's scroll factor.

setActorSpeed(actor-name, speed(int)) - Sets an actor's speed (how often they dance (or bop)).

setActorVisibility(actor-name, visible(bool)) - Sets an actor's visibility.

