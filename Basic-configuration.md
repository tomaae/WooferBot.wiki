# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Basic-configuration#page-purpose)
- [Login information](https://github.com/tomaae/WooferBot/wiki/Basic-configuration#login-information)
- [Various parameters](https://github.com/tomaae/WooferBot/wiki/Basic-configuration#various-parameters)
- [Parser customization](https://github.com/tomaae/WooferBot/wiki/Basic-configuration#parser-customization)


# Page purpose
This page explains basic configuration such as authentication and global parameters.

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
    "CurrectMascot": "malamute",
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
nightbot, streamlabs, streamelements, stay_hydrated_bot, botisimo, wizebot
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
