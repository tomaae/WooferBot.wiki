# Table of contents
- [Login information](https://github.com/tomaae/WooferBot/wiki/Configuration-file#login-information)
- [Various parameters](https://github.com/tomaae/WooferBot/wiki/Configuration-file#various-parameters)
- [Parser customization](https://github.com/tomaae/WooferBot/wiki/Configuration-file#parser-customization)
- [Customize notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#customize-notifications-and-commands)
- [Customize user activities](https://github.com/tomaae/WooferBot/wiki/Configuration-file#customize-user-activities)
- [Enabling/Disabling notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#enablingdisabling-notifications-and-commands)
- [Mapping mascot actions to notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#mapping-mascot-actions-to-notifications-and-commands)
- [Configuring custom timers/scheduled messages](https://github.com/tomaae/WooferBot/wiki/Configuration-file#configuring-custom-timersscheduled-messages)
- [Configuring custom commands](https://github.com/tomaae/WooferBot/wiki/Configuration-file#configuring-custom-commands)
- [Customize front-end - CSS Styles](https://github.com/tomaae/WooferBot/wiki/Configuration-file#front-end-customization---css-styles)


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
        self.Messages["woofer_greet"] = [
            "[Hello;Hi;Hey;Hewwo;Ello] {sender}, can I have some treats please?",
            "[Hello;Hi;Hey;Hewwo;Ello] {sender}!? Are you here to pet me? Or to give me wet food? Either one is fine, just let me know! ^..^"
        ]
```

**Inline randomizer**
You can use inline randomizer as follows (Multiple inline randomizers can be used per message):
```
[Hello;Hi;Hey;Hewwo;Ello]
```
One of the options will be picked for a particular block.

**List of messages**
- woofer_new_chatter
- woofer_follow
- woofer_sub
- woofer_resub
- woofer_giftsub
- woofer_bits
- woofer_raid
- woofer_host
- woofer_greet
- woofer_lurk
- woofer_unlurk
- woofer_shoutout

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

# Mapping mascot actions to notifications and commands
ActionMapping allows you to map available mascot actions to notification and commands (including custom commands).
All notification and commands will use DEFAULT mapping unless new mapping is created for them.
*It is not recommended to remove DEFAULT mapping*

```
    "ActionMapping": {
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

# Front-end customization - CSS Styles
CSS classes for front-end. Used to change colors, borders, shadows and size of UI.

```
{
    "Styles": {
        ".message|background-color": "#fef7ed",
        ".message|border-color": "#ffba70",
        ".message|border-width": "4px",
        ".message|border-radius": "4px",
        ".message|box-shadow": "-1px -1px 0 #fff, 1px -1px 0 #fff, -1px 1px 0 #fff, 1px 1px 0 #fff",
        ".message|font-size": "22px",
        ".message|font-weight": "900",
        ".message|color": "#b16a16",
        ".message|font-family": "Fira Sans",
        ".user|color": "#ffba70",
        ".user|font-size": "24px",
        ".user|letter-spacing": "3px",
        ".user|text-shadow": "-1px -1px 0 #b16a16, 1px -1px 0 #b16a16, -1px 0 0 #b16a16, 1px 0 0 #b16a16, -1px 1px 0 #b16a16,0 -1px 0 #b16a16, 0 1px 0 #b16a16, 1px 1px 0 #b16a16, 3px 3px 3px #ffba70",
        ".message div:first-child|border-right-color": "#ffba70",
        ".message div:first-child|border-width": "23px 23px 0 0",
        ".message:after|border-right-color": "#fff",
        ".message:after|border-width": "29px 29px 0 0",
        ".image|border-color": "#ffba70",
        ".image|border-width": "2px",
        ".image|border-radius": "7px",
        ".image|box-shadow": "-1px -1px 0 #fff, 1px -1px 0 #fff, -1px 1px 0 #fff, 1px 1px 0 #fff"
    }
}
```

**List of classes**
- message - Message bubble
- message div:first-child - Message bubble arrow
- .message:after - Stroke around message bubble arrow (Continuation of ".message|box-shadow")
- image - Optional image in message bubble