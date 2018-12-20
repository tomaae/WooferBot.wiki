# Create a directory structure
1. Create a subdirectory withing "Mascots" directory with a name of your mascot.
2. Create following subdirectories within your mascot directory: "images", "audio"
3. Create empty configuration file within your mascot directory: "mascot.json"

*Example directory structure:*
```
\mascots\mycat\
\mascots\mycat\audio\
\mascots\mycat\images\
\mascots\mycat\mascot.json
```

# Configure mascot
Mascot configuration file is used to map global names to custom images and configure their appearance time.

Example:
```
{
    "mascotImages": {
        "Idle": {
            "Image": "idle.png"
        },
        "Wave": {
            "Image": "wave.png",
            "MouthHeight": 95,
            "Time": 5
        },
        "Happy": {
            "Image": "happy.png",
            "MouthHeight": 95,
            "Time": 7
        },
        "Snack": {
            "Image": "snack.png",
            "MouthHeight": 95,
            "Time": 7
        }
    },
    "mascotAudio": {
        "Wave": {
            "Audio": "hi.mp3",
            "Volume": 0.2
        },
        "Happy": {
            "Audio": "happy.mp3",
            "Volume": 0.2
        },
        "Snack": {
            "Audio": "nom.mp3",
            "Volume": 0.2
        }
    },
    "mascotStyles": {
        "MascotMaxWidth": 150,
    }
}
```

***List of activities***
- Idle
- Wave
- Happy
- Snack

*It is recommended to follow list of activities for easier mascot setup. You can also create additional activities with custom names (Custom Images and Audio activity names does not have to match).*

***List of parameters***
- Image - Image file name (preferred: png for static, gif for animated)
- MouthHeight - Height of mascot's mouth in this image. Message bubble arrow will be set to this height.
- Time - Image duration (also used for timing in case of animated files)
- Audio - Audio file name (preferred: mp3)
- Volume - Audio volume level 0-1 (Accepts decimal values)

***List of styles***
- MascotMaxWidth - Width of widest image