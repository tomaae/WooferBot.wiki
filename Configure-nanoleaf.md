# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Configure-nanoleaf#page-purpose)
- [Initial configuration](https://github.com/tomaae/WooferBot/wiki/Configure-nanoleaf#initial-configuration)
- [Mapping mascot poses to notifications and commands](https://github.com/tomaae/WooferBot/wiki/Configure-nanoleaf#mapping-mascot-poses-to-notifications-and-commands)

# Page purpose
This page explains how to integrate Nanoleaf and use light scenes for notifications.

# Initial configuration
Enable Nanoleaf in the configuration file. IP will be automatically detected and quick setup will guide you and setup token.

```
{
    "NanoleafEnabled": true,
    "NanoleafIP": "10.0.0.1",
    "NanoleafToken": "qwertyuiopasdfghjklzxcvbnm"
}
```
**NanoleafEnabled**
Enable nanoleaf integration: true/false

**NanoleafIP**
Nanoleaf IP address

**NanoleafToken**
Nanoleaf connection token

# Mapping mascot poses to notifications and commands
Add "Nanoleaf" entry for pose mapping and enter Nanoleaf motion as its value.

```
    "PoseMapping": {
        "follow": {
            "Image": "Wave",
            "Audio": "Wave",
            "Nanoleaf": "Nemo"
        },
        "sub": {
            "Image": "Sub",
            "Audio": "Sub",
            "Nanoleaf": "Orange Beat"
        }
    }
}
```
