# FB20406450 - SwiftUI macOS: Content outside of SafeAreaPadding not interactive


## Scenario

A SwiftUI app with a ScrollView that has a `.safeAreaInset()` and some of the content has `.ignoresSafeArea()` set. The content is filled with buttons which change color on interaction.

The content is displayed outside of the safe area as expected. When scrolling the content, it scrolls outside of the .vertical safe area and is still interactive. 


## Issue

The content outside of the .horizontal safe area (perpendicular to the scroll direction) is not interactive. 

	
## Example code

The example shows the described scenario.

![screenshot](./screenshot.png)  


## Tested on

I previously filed the issue as FB18231015 for iOS, which is fixed with in the iOS 26 Release. But the issue also happens on macOS.

    - macOS Version 26.0 (25A354)
