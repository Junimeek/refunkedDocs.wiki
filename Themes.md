# Themes
A theme is the on-screen text that's always onscreen during a song. By default, the RFE theme will be your selected theme.

## How to change your theme
To switch what theme you're using in-game, Go to the options menu, and hit A or D to switch your theme.

So, now that you know how to change your theme, the question is, "Can I make my own?"; Well, the answer is YES, you can!

## Creating a theme
Themes are created by making a new JSON file in `assets/themes/`.

Here is what RFE's theme JSON looks like:
```json
{
    "HealthbarEnabled": true,
    "ScoreEnabled": true,
    "Score": {
        "bouncetween": {
            "enabled": false
        },
        "center": [true, false],
        "customization": {
            "fontsize": 20
        },
        "text": [
            "Score: [score] | Misses: [misses] | Accuracy: [noterating] ([accuracy]%)",
            "Score: [score] | Misses: [misses] | Accuracy: [noterating] ([accuracy]%)",
            "Score: [score] | Misses: [misses] | Accuracy: [noterating] ([accuracy]%)",
            "Score: [score] | Misses: [misses] | Accuracy: [noterating] ([accuracy]%)"
        ],
        "y": [598, 120, 598, 120]
    },
    "WatermarkEnabled": true,
    "Watermark": {
        "customization": {
            "fontsize": 16
        },
        "scrolls": true,
        "text": [
            "[song] [difficulty] | [min]:[sec] left | FNF RFE",
            "Watching [randomdev] play [song] on [difficulty] | [min]:[sec] left | FNF RFE",
            "Practicing [song] on [difficulty] | [min]:[sec] left | FNF RFE",
            "Watching [randomdev] practice [song] on [difficulty] for some reason | [min]:[sec] left | FNF RFE"
        ],
        "x": [4, 4, 4, 4],
        "y": [698, 698, 698, 698]
    },
    "RatingStyle": "RFE"
}
```

Looks confusing at first, doesn't it? You're probably thinking "Why is the score text copy-pasted four times??" Well, once you learn why theres a ton of lines, you'll get the hang of it.

## Normal, Practice, and Botplay strings
So, first let's answer the question of why there are multiple lines of the same text. Well, the answer is simple: There are four different modes to play the game. And each mode changes what text will appear on-screen. You know how Psych Engine has text below the time bar that says either "BOTPLAY" or "PRACTICE" when either of those are being used? Well, it's the same concept here: The first string is normal mode, the second string is for botplay, the third string is for practice, and the fourth string is for having both botplay and practice mode on at the same time, because why not.

# Variables
