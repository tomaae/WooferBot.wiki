# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Create-custom-commands#page-purpose)
- [Configuring custom commands](https://github.com/tomaae/WooferBot/wiki/Create-custom-commands#configuring-custom-commands)
- [Mapping mascot poses to custom commands](https://github.com/tomaae/WooferBot/wiki/Create-custom-commands#mapping-mascot-poses-to-custom-commands)

# Page purpose
This page explains how to create custom commands.


# Configuring custom commands
You can create simple custom replies using "Commands".

*Example:*
```
    "Commands": {
        "!hello": {
            "Message": "[Hello;Hi;Hey;Hewwo;Ello] {sender} :3",
            "Image"  : "",
            "Enabled": 1,
            "Access" : ""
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

# Mapping mascot poses to custom commands
PoseMapping allows you to map available mascot poses to your custom commands.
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
```