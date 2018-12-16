
### Login
```
{
    "TwitchChannel": "",
    "TwitchOAUTH": ""
}
```
**TwitchChannel**
lower case channel name

**TwitchOAUTH**
How to obtain a Twitch OAUTH: www.twitchapps.com/tmi/

### Parser customization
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

### Parameters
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

### Styles
```
{
    "Styles": {
        ".corgi|width": "150px",
        ".alertbox|bottom": "95px",
        ".alertbox|left": "160px",
        ".alertbox|background-color": "#fef7ed",
        ".alertbox|border-color": "#ffba70",
        ".alertbox|border-width": "4px",
        ".alertbox|border-radius": "4px",
        ".alertbox|font-size": "22px",
        ".alertbox|font-weight": "900",
        ".alertbox|color": "#b16a16",
        ".alertbox|font-family": "Fira Sans",
        ".user|color": "#ffba70",
        ".user|font-size": "24px",
        ".user|letter-spacing": "3px",
        ".avatar|border-color": "#ffba70",
        ".avatar|border-width": "2px",
        ".avatar|border-radius": "7px",
        ".user|text-shadow": "",
        ".alertboxhelper|border-right-color": "#ffba70",
        ".alertboxhelper|border-width": "23px 23px 0 0",
        ".alertboxhelper:after|border-right-color": "#fff",
        ".alertboxhelper:after|border-width": "29px 29px 0 0"
    }
}
```
CSS classes for front-end

### Messages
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

### Activities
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
Used in shoutout for stream category. Multiple lines can be used, same as with messages.
Blank space at the beginning is mandatory.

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

### Enabling/Disabling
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

### Custom Timers/Scheduled Messages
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
- Name: Name of the Timer (Not shown on stream)
- Timer: Timer in minutes
- Enabled: (0/1)
- Image: Optional image (has to be places into "images" directory)
- Message: Message shows on screen
- LastShown: Internal parameter, do not modify

### Custom commands
*Example:*
```
{
    "Commands": {
        "!hello": {
            "Message": "[Hello;Hi;Hey;Hewwo;Ello] {sender} :3"
        }
    }
}
```
Simple custom commands