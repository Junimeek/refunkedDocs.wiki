# Auto-Defined Variables
This is a list of RFE Lua's auto-defined variables.

## Actor variables
`boyfriend`, `girlfriend`, and `opponent` are the default names given to the character sprites. Alternatively, `bfSprite`, `gfSprite`, and `dadSprite` can be used, respectively.

`boyfriendMidpointX` - Boyfriend's X midpoint. Useful for camera stuff.\
`boyfriendMidpointY` - Boyfriend's Y midpoint. Useful for camera stuff.\
`boyfriendName` - Boyfriend actor/player's name.

`opponentMidpointX` - Opponent's X midpoint. Useful for camera stuff.\
`opponentMidpointY` - Opponent's Y midpoint. Useful for camera stuff.\
`opponentName` - Opponent actor/player's name.

`girlfriendName` - Girlfriend actor/player's name.

## Song variables
`bpm` - BPM of the song.\
`curBPM` - Current BPM.\
`curBeat` - The current beat.\
`curStep` - The current step.

`songData` - Data of the song; usually, this is the name of a chart JSON, or within the JSON its the `"song": "[data]"` variable.\
`songName`- Name of the song; this is the `"songName": "[name]"` variable of a chart JSON.

`instLength` - Length of the instrumental.\
`instPosition` - Current position of the instrumental.\
`vocalsLength` - Length of the vocals.\
`vocalsPosition` - Current position of the vocals.

`songPosition` - Position of song gave by Conductor.\
`crochet` - Crochet from Conductor.\
`stepCrochet` - stepCrochet from Conductor.

## Strum variables
If you didn't know, the gray arrows that are always at the top/bottom of the screen is known as the strum.\
For all of the variables below, replace `#` with a number between 0 and 3: for example, `defaultOpponentStrumX2` refers to the default x-pos of the opponent's Up arrow.

`defaultOpponentStrumX#` - Default x-position for each opponent strum.\
`defaultPlayerStrumX#` - Default x-position for each player strum.\
`defaultOpponentStrumY#` - Default y-position for each opponent strum.\
`defaultPlayerStrumY#` - Default y-position for each player strum.

## Other variables
`health` - The player's health.\
`optimized` - Tells if game is optimized.\
`notOptimized` - Tells if game is NOT optimized.\
`rootDir` - Root directory of assets (works with mods).
