# FTCoreUtility

FTCoreUtility is a shared component used accross MobileCore. This contains most frequently used extension utilities.

* Application Theming
* View Layout Constraints 
* Keychain Wrapper
* Extensions for Generic Utilities 
* Reflection
* Link Detection

### Application Theming

FTCoreUtility provides iOS developers the ability to create a coherent color theme throughout their entire application, removing the need to mess with the dozens of UIAppearance proxies for each UI component in a single line of code.

It provides hierarchical management of themes based on user defined components, so that it is easy to over-ride your default theme for particular contexts.

Themes are customized via JSON configuration file which make them easy for editing. Additionally, this repository can build a theme browser universal application that designers may use to see the themes already configured.

All you need to do is load the respective `Themes.json` file once and you are all set for start developing the application. 

Incase if you need to use images for background, all you need to also load respetive image's source `Bundle` into FTThemesManager.

```swift
 if
    let theme = Bundle.main.path(forResource: "Themes", ofType: "json"),
    let themeContent: FTThemeDic = try! theme.jsonContentAtPath() {
        FTThemesManager.setupThemes(themes: themeContent, imageSourceBundle: [Bundle(for: AppDelegate.self)])
 }
 
 //Searches for respective bundle's name in main
 FTThemesManager.addImageSourceBundle(imageSource: "AppDelegate".bundle())
 
 //Loads the bundle respetive to the class's Module
 FTThemesManager.addImageSourceBundle(imageSource: Bundle(for: AppDelegate.self))
 
```

#### Theme Configuration

The appearance of each unique property can be added as entity in `Themes.json` and set the respective property name for UIElements. 

* `@IBInspectable public var theme: String?` — inspectable property to set appearance style from Interface Builder for all UIView elements

#### Usage
![UIElements: Button theme](https://github.com/ppraveentr/Gif-images/blob/master/MobileCore-Button-Tap.gif)
```swift
//Enabled Button
 let button = FTButton()
 button.theme = "button14R"
 button.setTitle("Tap me", for: .normal)
        
//Disabled Button
 let buttonDisabled = FTButton()
 buttonDisabled.theme = "button14R"
 buttonDisabled.setTitle("Disabled", for: .normal)
 buttonDisabled.isEnabled = false
```

#### Themes.json sample
Here is the sample Theme.json used in 'FTMobileCoreSampleWorkspace'.

```json
{
    "type": "Themes",
    "color": {
        "default": "#FFFFFF",
        "clear": "clear",
        "black": "#000000",
        "red": "#b70b39",
        "white": "#FFFFFF"
    },
    "font": {
        "default": {
            "name": "system",
            "size": "13.0"
        },
        "system14": {
            "_super": "default",
            "size": "14.0"
        }
    },
    "appearance": {
        "UINavigationBar:UINavigationController": {
            "barTintColor": "white",
            "tintColor": "white",
            "isTranslucent": false,
            "backgroundImage": {
                "default": "@Pixel"
            },
            "shadowImage": "@empty"
        },
        "UINavigationBar": {
            "barTintColor": "black",
            "isTranslucent": true
        },
        "UISegmentedControl": {
            "tintColor": "black",
            "backgroundImage": {
                "default": "@upArrow",
                "selected": "@Pixel"
            },
        }
    },
    "components": {
        "FTView": {
            "default": {
                "backgroundColor": "white"
            }
        },
        "FTButton": {
            "default": {
                "textfont": "system14",
                "textcolor": "black",
                "backgroundColor": "clear",
                "layer": {
                    "cornerRadius": 5,
                    "borderWidth": 2,
                    "borderColor": "red"
                }
            },
            "button14R": {
                "_super": "default",
                "textcolor": "red"
            },
            "button14R:highlighted": {
                "_super": "default",
                "textcolor": "green"
            },
            "button14R:disabled": {
                "_super": "default",
                "textcolor": "yellow"
            }
        },
        "FTLabel": {
            "default": {
                "textfont": "system14",
                "textcolor": "black",
                "backgroundColor": "clear",
                "isLinkUnderlineEnabled": true,
                "isLinkDetectionEnabled": true
            },
            "system14R": {
                "_super": "default",
                "textcolor": "red"
            }
        }
    }
}
```
