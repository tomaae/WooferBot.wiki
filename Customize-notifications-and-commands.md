# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#page-purpose)
- [Customize notifications and commands](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#customize-notifications-and-commands)
- [Customize user activities](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#customize-user-activities)
- [Enabling/Disabling notifications and commands](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#enablingdisabling-notifications-and-commands)
- [Mapping mascot poses to notifications and commands](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#mapping-mascot-poses-to-notifications-and-commands)
- [Configuring custom timers/scheduled messages](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#configuring-custom-timersscheduled-messages)
- [Configuring custom commands](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#configuring-custom-commands)


# Page purpose
This page explains how to customize notification, add custom commands and timers.

# Customize notifications and commands
"Messages" are used to customize replies to default notifications and commands.
It is possible to define multiple replies for each message and have bot pick one on random.

*Example:*
```
{
    "Messages": {
        "woofer_sub": [
            "[Hello;Hi;Hey;Hewwo;Ello] {sender}, thank you for becoming our best friend ^..^"
        ]
    }
}
```
**Adding multiple types of replies**
```
{
    "Messages": {
        "woofer_greet": [
            "[Hello;Hi;Hey;Hewwo;Ello] {sender}, can I have some treats please?",
            "[Hello;Hi;Hey;Hewwo;Ello] {sender}!? Are you here to pet me? Or to give me wet food? Either one is fine, just let me know! ^..^"
        ]
    }
}
```

**Inline randomizer**
You can use inline randomizer as follows (Multiple inline randomizers can be used per message):
```
[Hello;Hi;Hey;Hewwo;Ello]
```
One of the options will be picked for a particular block.

**List of messages**
- new_chatter
- follow
- sub
- resub
- giftsub
- bits
- raid
- host
- greet
- lurk
- unlurk
- shoutout

**List of substitutes**
- `{sender}` - Message sender / Notification initiator
- `{recipient}` - Recipient (Used in gift sub and shoutout)
- `{bits}` - Number of bits
- `{months}` - Number of months (Used in resub)
- `{activity}` - Activity (Used in shoutout for stream category)

# Customize user activities
"Activities" are used for shoutout command to append customized stream category text.
Same as with "Messages", multiple reply lines and inline randomizer can be used.
Blank space at the beginning of activity test is **required**.

*Example:*
```
{
    "Activities": {
        "Game": [
            " and they were last playing {activity}"
        ]
    }
}
```

**List of substitutes**
- {activity} - Game name or stream category

**List of activities**
- Game
- Art
- Makers and Crafting
- Food & Drink
- Music & Performing Arts
- Beauty & Body Art
- Science & Technology
- Just Chatting
- Travel & Outdoors
- Sports & Fitness
- Tabletop RPGs
- Special Events
- Talk Shows & Podcasts
- ASMR

# Enabling/Disabling notifications and commands
Allows to disable selective notifications and commands.
By default, all notifications and commands are enabled.

*Example:*
```
{
    "Enabled": {
        "new_chatter": 0,
        "greet": 1
    }
}
```
0 - Disabled
1 - Enabled

**List of parameters**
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

# Mapping mascot poses to notifications and commands
PoseMapping allows you to map available mascot poses to notification and commands (including custom commands).
All notification and commands will use DEFAULT mapping unless a mapping is created for them.

```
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

# Configuring custom commands
You an create simple custom replies using "Commands".

*Example:*
```
{
    "Commands": {
        "!hello": {
            "Message": "[Hello;Hi;Hey;Hewwo;Ello] {sender} :3",
            "Image"  : "",
            "Enabled": 1,
            "Access" : ""
        }
    }
}
```
**List of parameters**
- Message - Message shown on screen
- Image - Optional image (has to be places into "images" directory)
- Access
  - "" - Everyone can use the command if left empty
  - "mod" - Only mods or broadcaster can use the commands
  - "broadcasted" - Only broadcaster can use the commands
- Enabled - (0/1)