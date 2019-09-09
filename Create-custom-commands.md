# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#page-purpose)
- [Configuring custom commands](https://github.com/tomaae/WooferBot/wiki/Customize-notifications-and-commands#configuring-custom-commands)


# Page purpose
This page explains how to create custom commands.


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