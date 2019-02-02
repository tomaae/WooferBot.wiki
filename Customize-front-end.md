# Table of contents
- [Page purpose](https://github.com/tomaae/WooferBot/wiki/Customize-front-end#page-purpose)
- [Styles](https://github.com/tomaae/WooferBot/wiki/Customize-front-end#styles)


# Page purpose
This page explains how to customize color, shape and other properties for a speech bubble.

# Styles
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