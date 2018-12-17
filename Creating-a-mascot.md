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
    "Idle": {
        "Image": "idle.png"
    },
    "Wave": {
        "Image": "wave.png",
        "Audio": "hi.mp3",
        "Time" : 5
    },
    "Happy": {
        "Image": "happy.png",
        "Audio": "happy.mp3",
        "Time" : 7
    },
    "Snack": {
        "Image": "snack.png",
        "Audio": "nom.mp3",
        "Time" : 7
    }
}
```

***List of activities***
- Idle
- Wave
- Happy
- Snack

*It is recommended to follow list of activities for easier mascot setup.* You can also create additional activities with custom names.

***List of parameters***
- Image - Image file name (preferred: png for static, gif for animated)
- Audio - Audio file name associated to activity (preferred: mp3)
- Time - Image duration (also used for timing in case of animated files)