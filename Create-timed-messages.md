# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Create-timed-messages#page-purpose)
- [Configuring custom timers/scheduled messages](https://github.com/tomaae/WooferBot/wiki/Create-timed-messages#configuring-custom-timersscheduled-messages)
- [Mapping mascot poses to timed messages](https://github.com/tomaae/WooferBot/wiki/Create-timed-messages#mapping-mascot-poses-to-timed-messages)


# Page purpose
This page explains how to create and edit timers.

# Configuring custom timers/scheduled messages
Allows to schedule a message to appear every X number of minutes.

*Example:*
```
{
    "ScheduledMessages": [
        {
            "Name": "Twitter",
            "Timer": 30,
            "Enabled": 1,
            "Image": "twitterlogo.png",
            "Message": "Check out my twitter @Tomaae_ for stream updates.",
            "LastShown": 1544893802
        }
    ]
}
```

**List of parameters**
- Name - Name of the Timer (Not shown on stream)
- Timer - Timer in minutes
- Enabled - (0/1)
- Image - Optional image (has to be places into "images" directory)
- Message - Message shown on screen
- LastShown - Internal parameter, do not modify


# Mapping mascot poses to timed messages
PoseMapping allows you to map available mascot poses to notification and commands (including custom commands).
All notification and commands will use DEFAULT mapping unless a mapping is created for them.

```
{
    "PoseMapping": {
        "DEFAULT": {
            "Image": "Wave",
            "Audio": "Wave"
        },
        "!hello": {
            "Image": "Happy",
            "Audio": "Happy"
        }
    }
}
```

**List of predefined notification and commands**
- new_chatter
- greet
- follow
- raid
- host
- autohost
- sub
- resub
- subgift
- anonsubgift
- bits
- lurk
- shoutout
