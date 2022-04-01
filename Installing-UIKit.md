# Create a project
Go to Xcode and create a project for iOS.
1. Enter a project name
1. Select Swift as your language option
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-MX6YeOLsGVRoMoJ21Gz%2F-MX6Yjv6qOV3GbInde2I%2Fimage%20(9).png?alt=media&token=63de5236-1773-4db4-acde-9c3d82ec4d30)


# Using Dependency Manager
`AmityUIKit` supports installation via dependency managers.
* SwiftPM
* Cocoapods
* Carthage

# SwiftPM Installation
To integrate AmityUIKit into your project via SwiftPM, please follow the instruction below.
* Add a Package Dependency
Enter the repository URL to search the package, and choose to install AmityUIKit.
```swift
https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-SwiftPM
```

# Carthage Installation
Carthage is a decentralized dependency manager that builds your dependencies and provides you with binary frameworks. To integrate the Amity Social UIKit. First, add the following to your Cartfile.

```swift
binary "https://raw.githubusercontent.com/AmityCo/Amity-Social-Cloud-UIKit-iOS/main/AmityUIKit.json" ~> 2.0
```

Now you can install Amity Social UIKit into your project by running the following command.

```swift
$ carthage update
```

# Cocoapods Installation
If you are using CocoaPods to integrate Amity Social UIKit into your Xcode project. First, open a terminal and run this command to create Podfile.

```swift
$ pod init
```

Then, add the following lines to the Podfile

```swift
source "https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS.git"
target 'SampleApp' do
  use_frameworks!
  pod 'AmityUIKit'
end
```

Now you can install Amity Social UIKit into your project.

```swift
$ pod install
```


If problems happen during `pod install` step. Please try clean Cocoapods cache before running `pod install` again.

To clear cache please go to` ~/Library/Caches/Cocoapods` and remove all folders.

If this doesn't work, please do visit the Cocoapods [Gitbub repo](https://github.com/CocoaPods/Specs) for further resolutions.

# Usage
After finished installing SDK. You will be able to import AmityUIKit.

```swift
import AmityUIKit
```


| :memo:        | AmityUIKit already includes our SDK. Don’t install AmitySDK separately if you have already installed the UIKit.      |
|---------------|:------------------------|