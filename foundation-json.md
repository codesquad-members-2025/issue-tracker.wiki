```json
{
  "version": "1.0.4",
  "metadata": {},
  "collections": [
    {
      "name": "primitives",
      "modes": [
        {
          "name": "Mode 1",
          "variables": [
            {
              "name": "grayscale/50",
              "type": "color",
              "isAlias": false,
              "value": "#FEFEFE"
            },
            {
              "name": "grayscale/100",
              "type": "color",
              "isAlias": false,
              "value": "#F7F7FC"
            },
            {
              "name": "grayscale/200",
              "type": "color",
              "isAlias": false,
              "value": "#EFF0F6"
            },
            {
              "name": "grayscale/300",
              "type": "color",
              "isAlias": false,
              "value": "#D9DBE9"
            },
            {
              "name": "grayscale/400",
              "type": "color",
              "isAlias": false,
              "value": "#BEC1D5"
            },
            {
              "name": "grayscale/500",
              "type": "color",
              "isAlias": false,
              "value": "#A0A3BD"
            },
            {
              "name": "grayscale/600",
              "type": "color",
              "isAlias": false,
              "value": "#6E7191"
            },
            {
              "name": "grayscale/700",
              "type": "color",
              "isAlias": false,
              "value": "#4E4B66"
            },
            {
              "name": "grayscale/800",
              "type": "color",
              "isAlias": false,
              "value": "#2A2A44"
            },
            {
              "name": "grayscale/900",
              "type": "color",
              "isAlias": false,
              "value": "#14142B"
            },
            {
              "name": "accent/blue",
              "type": "color",
              "isAlias": false,
              "value": "#007AFF"
            },
            {
              "name": "accent/navy",
              "type": "color",
              "isAlias": false,
              "value": "#0025E6"
            },
            {
              "name": "accent/red",
              "type": "color",
              "isAlias": false,
              "value": "#FF3B30"
            },
            {
              "name": "radius/medium",
              "type": "number",
              "isAlias": false,
              "value": 12
            },
            {
              "name": "radius/large",
              "type": "number",
              "isAlias": false,
              "value": 16
            }
          ]
        }
      ]
    },
    {
      "name": "tokens",
      "modes": [
        {
          "name": "Light",
          "variables": [
            {
              "name": "neutral/text/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/600"
              }
            },
            {
              "name": "brand/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            },
            {
              "name": "neutral/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/700"
              }
            },
            {
              "name": "brand/text/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "brand/surface/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            },
            {
              "name": "brand/surface/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "neutral/text/strong",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/900"
              }
            },
            {
              "name": "brand/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "neutral/surface/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/100"
              }
            },
            {
              "name": "neutral/surface/bold",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/200"
              }
            },
            {
              "name": "neutral/surface/strong",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            },
            {
              "name": "neutral/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/300"
              }
            },
            {
              "name": "danger/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "neutral/border/default-active",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/900"
              }
            },
            {
              "name": "danger/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "palette/blue",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "palette/navy",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/navy"
              }
            },
            {
              "name": "palette/red",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "palette/off-white",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            }
          ]
        },
        {
          "name": "Dark",
          "variables": [
            {
              "name": "neutral/text/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/500"
              }
            },
            {
              "name": "brand/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            },
            {
              "name": "neutral/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/400"
              }
            },
            {
              "name": "brand/text/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "brand/surface/weak",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/900"
              }
            },
            {
              "name": "brand/surface/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "neutral/text/strong",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            },
            {
              "name": "brand/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "neutral/surface/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/900"
              }
            },
            {
              "name": "neutral/surface/bold",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/700"
              }
            },
            {
              "name": "neutral/surface/strong",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/800"
              }
            },
            {
              "name": "neutral/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/600"
              }
            },
            {
              "name": "danger/text/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "neutral/border/default-active",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/300"
              }
            },
            {
              "name": "danger/border/default",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "palette/blue",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/blue"
              }
            },
            {
              "name": "palette/navy",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/navy"
              }
            },
            {
              "name": "palette/red",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "accent/red"
              }
            },
            {
              "name": "palette/off-white",
              "type": "color",
              "isAlias": true,
              "value": {
                "collection": "primitives",
                "name": "grayscale/50"
              }
            }
          ]
        }
      ]
    },
    {
      "name": "Typography",
      "modes": [
        {
          "name": "Style",
          "variables": [
            {
              "name": "display/bold32",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 32,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 48,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/bold20",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 20,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 32,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/bold16",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 16,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 24,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/bold12",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 12,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 16,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/medium20",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 20,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 32,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/medium16",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 16,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 24,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "display/medium12",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 12,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 16,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "selected/bold20",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 20,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 32,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "selected/bold16",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 16,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 24,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "selected/bold12",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 12,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Bold",
                "lineHeight": 16,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "available/medium20",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 20,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 32,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "available/medium16",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 16,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 24,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            },
            {
              "name": "available/medium12",
              "type": "typography",
              "isAlias": false,
              "value": {
                "fontSize": 12,
                "fontFamily": "Pretendard Variable",
                "fontWeight": "Medium",
                "lineHeight": 16,
                "lineHeightUnit": "PIXELS",
                "letterSpacing": 0,
                "letterSpacingUnit": "PERCENT",
                "textCase": "ORIGINAL",
                "textDecoration": "NONE"
              }
            }
          ]
        }
      ]
    },
    {
      "name": "Effects",
      "modes": [
        {
          "name": "Style",
          "variables": [
            {
              "name": "lightMode",
              "type": "effect",
              "isAlias": false,
              "value": {
                "effects": [
                  {
                    "type": "DROP_SHADOW",
                    "color": {
                      "r": 20,
                      "g": 20,
                      "b": 43,
                      "a": 0.04
                    },
                    "offset": {
                      "x": 0,
                      "y": 0
                    },
                    "radius": 8,
                    "spread": 0
                  }
                ]
              }
            },
            {
              "name": "darkMode",
              "type": "effect",
              "isAlias": false,
              "value": {
                "effects": [
                  {
                    "type": "DROP_SHADOW",
                    "color": {
                      "r": 20,
                      "g": 20,
                      "b": 43,
                      "a": 0.8
                    },
                    "offset": {
                      "x": 0,
                      "y": 0
                    },
                    "radius": 16,
                    "spread": 0
                  }
                ]
              }
            }
          ]
        }
      ]
    }
  ]
}
```