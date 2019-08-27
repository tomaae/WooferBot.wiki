# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Installation-and-use#page-purpose)
- [Requirements](https://github.com/tomaae/WooferBot/wiki/Installation-and-use#requirements)
- [Installation](https://github.com/tomaae/WooferBot/wiki/Installation-and-use#installation)
- [Add overlay](https://github.com/tomaae/WooferBot/wiki/Installation-and-use#add-overlay)
- [Starting WooferBot](https://github.com/tomaae/WooferBot/wiki/Installation-and-use#starting-wooferbot)


# Page purpose
This page explains initial installation process and first run.

# Requirements
WooferBot requires [Python](https://www.python.org/) programming language to run.
There are several options how to obtain python:
1. Use embedded python available on WooferBot release page which already includes all required modules and does not require installation.
2. [Download](https://www.python.org/downloads/release/python-372/) and install Python from official website (Recommended version 3.7) and install required modules manually or using pip.

Required modules:
- [websockets 7.0](https://github.com/aaugustin/websockets)

# Installation
1. [Download](https://github.com/tomaae/WooferBot/releases) and extract latest WooferBot version from installation page.  
*You can clone master branch repository if you want latest features, but it may contain issues*
2. Navigate to wooferbot directory on your filesystem.
3. If you are using embedded python supplied with WooferBot, place python37 directory into wooferbot main directory
4. To create initial configuration file, rename "settings.json.default" to "settings.json"
5. [Configure settings.json](https://github.com/tomaae/WooferBot/wiki/Basic-configuration) and customize as required

# Add overlay
Add `overlay.html` as web source into your broadcasting software (OBS, etc...).  
Recommended width: 1000px  
Recommended height: 500px  
 *OBS seems to have an issue with "local file" option. If it does not work for you, open overlay.html in your browser and use URL instead*

Best practices:
- Do not use "Shutdown source when not visible"
- Add WooferBot into dedicated scene
- Add WooferBot scene into all other scenes  
  *This approach will prevent using multiple web sources which would require more system resources and create possible conflicts or missed notifications*

# Starting WooferBot
To start WooferBot run `python37\python.exe wooferbot.py` for embedded python, or `python.exe wooferbot.py` for standard installation.  
You can create a shortcut for easier execution.