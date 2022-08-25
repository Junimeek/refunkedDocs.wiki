# Example code
Some example scripts [incomplete].

## Basic Stage
```lua
function create()
    makeSprite("bg", "assets/shared/images/stageback.png", -600, -200, true)
    setSpriteScrollFactor("bg", 0.9, 0.9)
    addSprite("bg", false);

    makeSprite("stagefront", "assets/shared/images/stagefront.png", -650, 600, true)
    setSpriteGraphicSize(giveSpriteWidth("stagefront") * 1.1, giveSpriteWidth("stagefront") * 1.1)
    setSpriteScrollFactor("stagefront", 0.9, 0.9)
    addSprite("stagefront", false)

    makeSprite("stagecurtains", "assets/shared/images/stagecurtains.png", -500, -300, true)
    setSpriteGraphicSize(giveSpriteWidth("stagecurtains") * 0.9, giveSpriteWidth("stagecurtains") * 0.9)
    setSpriteScrollFactor("stagecurtains", 1.3, 1.3)
    addSprite("stagecurtains", false)
end
```
This code is included in RFE's files in `assets/stages/testStage.lua`. First, it will make a simple with the name `"bg"`, at position `-600, -200`, with antialiasing set to `true`. Then, it will set the sprite scroll factor to `0.9, 0.9`. Finally, it will add the sprite to the stage.