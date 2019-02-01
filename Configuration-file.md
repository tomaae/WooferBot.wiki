# Table of contents
- [Login information](https://github.com/tomaae/WooferBot/wiki/Configuration-file#login-information)
- [Various parameters](https://github.com/tomaae/WooferBot/wiki/Configuration-file#various-parameters)
- [Parser customization](https://github.com/tomaae/WooferBot/wiki/Configuration-file#parser-customization)
- [Customize notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#customize-notifications-and-commands)
- [Customize user activities](https://github.com/tomaae/WooferBot/wiki/Configuration-file#customize-user-activities)
- [Enabling/Disabling notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#enablingdisabling-notifications-and-commands)
- [Mapping mascot poses to notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#mapping-mascot-poses-to-notifications-and-commands)
- [Configuring custom timers/scheduled messages](https://github.com/tomaae/WooferBot/wiki/Configuration-file#configuring-custom-timersscheduled-messages)
- [Configuring custom commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#configuring-custom-commands)
- [Customize front-end](https://github.com/tomaae/WooferBot/wiki/Configuration-file#customize-front-end)


# Login information
Login information for your twitch.tv account. These parameters are **mandatory** for bot to work.

```
{
    "TwitchChannel": "",
    "TwitchOAUTH": ""
}
```
**TwitchChannel**
Channel name

**TwitchOAUTH**
How to obtain a Twitch OAUTH: www.twitchapps.com/tmi/  
_Never share your Twitch OAUTH with anyone. If someone seen your OAUTH, generate new one as soon as possible._

# Various parameters
Various configurable parameters.

```
{
    "CurrectMascot": "tabby",
    "GlobalVolume": 0.2,
    "MinBits": 0,
    "Bots": []
}
```
**CurrectMascot** is the name of active mascot

**GlobalVolume** adjust volume as needed

**MinBits** minimum amount of bits for triggering the notification

**Bots** list of bots on your channel. This parameter is used for ignoring greetings
Syntax:
```
"Bots": ["mybot1", "mybot2"]
```
Common bots are already included:
```
nightbot, streamelements, stay_hydrated_bot, botisimo, wizebot
```

# Parser customization
This section is used to customize notifications which relies on chat parser.

```
{
    "HostMessage": "is now hosting you.",
    "AutohostMessage": "is auto hosting you",
    "FollowMessage": "Thank you for the follow!"
}
```
Modify **HostMessage** and **AutohostMessage** as needed for different language.
These messages are send as DM only to broadcaster.

**FollowMessage**
New follower notification is parsed from chat. If your chatbot replies with different text, modify the parameter as needed.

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

# Customize front-end
You can use styles to customize front-end.

```
{
    "Styles": {
        "BackgroundColor": "#fef7ed",
        "BorderColor": "#ffba70",
        "BorderWidth": 4,
        "BorderRadius": 4,
        "BorderStrokeColor": "#ffffff",
        "TextFontFamily": "Fira Sans",
        "TextSize": 22,
        "TextWeight": 900,
        "TextColor": "#ffba70",
        "HighlightTextSize": 24,
        "HighlightTextSpacing": 3,
        "HighlightTextColor": "#ffba70",
        "HighlightTextStrokeColor": "#b16a16",
        "HighlightTextShadowColor": "#ffba70",
        "HighlightTextShadowOffset": 3
    }
}
```

- "BorderRadius" - Border edge roundness (specify 0 for sharp borders)
- "BorderStrokeColor" - 1 pixel stroke around the border, recommended due to changing colors on stream (enter empty value "" to disable border stroke) 
- "TextWeight" - Text boldness 100 - 900 (in increments by 100). Text "normal", "bold", "bolder" and "lighter" can also be used
- "HighlightTextSpacing" - Specify 0 to disable text spacing
- "HighlightTextStrokeColor", "HighlightTextShadowColor", "HighlightTextShadowOffset" - all 3 parameters have to be specified. "HighlightTextShadowOffset" can be set to 0 to disable shadow.