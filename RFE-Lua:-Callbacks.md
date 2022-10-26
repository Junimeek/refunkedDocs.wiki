# Callbacks
Everything that RFE will check.

## Basic Callbacks
Functions that can be run. lol
***
`create()` - Checks for functions on stage creation. This is basically the function where a lot of your scripting will be in.

`endSong()` - Checks for functions on song end.

`beatHit()` - Checks for a function every beat hit.

`stepHit()` - Checks for functions every step hit.

`update(elapsed)` - Checks for functions every frame.\
Just leave the text `elapsed` in the parameter, as many people use varying frame rates.
***


## Relative Callbacks
Functions that are run either before or after a basic callback.
***
`postCreate()` - Checks for functions after `create()` is run.\
If any sprites are created within this function, they will appear above all other sprites on the stage, including characters and the "3, 2, 1, GO!" sprites.

`postSongCountdown()` - Checks for functions after the song countdown ends.

`postUpdate()` - Checks for functions after `update(elapsed)` is run.

`preBeatHit()` - Checks for functions before `beatHit()` is run.

`preSongCountdown()` - Checks for functions before the song countdown begins.

`preStepHit()` - Checks for functions before `stepHit()` is run.
***


## Note Hit functions
These are functions related to note detection.\
All will have the parameters of `(noteData, isSustainNote, mustPress, noteType, noteID)`. For example, `goodNoteHit(noteData, isSustainNote, mustPress, noteType, noteID)`.
***
`goodNoteHit()` - Checks for when the player or CPU hits a good note, or any note that is not counted as a miss.

`noteMiss()` - Checks for when the player misses a note, via tapping late or when no note is there.

`opponentNoteHit()` - Checks for functions when your opponent hits a note.

`playerNoteHit()` - Checks for functions when you correctly hit a note.
***


## Other callback functions
`actorAnimFinishCallback(callbackName)` - Checks for functions when an actor's animation is finished.\
Callback name is defined using the `addActorFinishCallback(actor, callbackName)` function *[see Actors page]*.

`spriteAnimFinishCallback(callbackName)` - Checks for functions when a sprite's animation is finished.\
Callback name is defined using the `addSpriteFinishCallback(spriteName, callbackName)` function *[see Sprites page]*.
***