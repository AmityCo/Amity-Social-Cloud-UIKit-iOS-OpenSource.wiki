Our video functionality within the AmityUIKit allows for richer, interactive experiences by enabling live streaming on your application.

More than ever, videos are increasingly dominating mobile screens. From fun short-form clips to promote new products to live-streamed talk shows to educate your customers, videos have the potential to transform the way customers experience your brand.

![](https://docs.amity.co/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FuHTRB3hLdywJuuDIQDGZ%2Fvideouikit.png?alt=media&token=a966dab0-4dac-4207-8d0a-e96cdea5b164)

# Livestream

The UIKit now supports live stream posts so you can create and watch live streams.

## Installation 
To enable live stream functionalities easily, we’ve provided AmityUIKitLiveStream, which is built on top of AmityUIKit and AmitySDK.
The plugin provides:
* `LiveStreamBroadcastViewController` to create and broadcast live stream posts
* `LiveStreamPlayerViewController` to watch live streams

The live stream plugin can be installed via Swift Package Manager with these steps:
1. In Xcode, select **File** > **Swift Packages** > **Add Package Dependency**.
1. Specify the Repository: https://github.com/AmityCo/Amity-Social-Cloud-UIKit-LiveStream-iOS-SwiftPM.
1. Select **Up to Next Major**, then click **Next**.
1. Select `AmityUIKitLiveStream`, then click **Finish**.

After successfully installing the plugin, you must override the live stream behaviors with these steps:
1. Create `AmityEventHandler` subclass, and override live stream functions.

```swift
import UIKit
import AmityUIKit
import AmitySDK
import AmityUIKitLiveStream

class CustomEventHandler: AmityEventHandler {
    
    override func createLiveStreamPost(
        from source: AmityViewController,
        targetId: String?,
        targetType: AmityPostTargetType,
        destinationToUnwindBackAfterFinish: UIViewController
    ) {
        
        let broadcastVC =
            LiveStreamBroadcastViewController(client: AmityUIKitManager.client, targetId: targetId, targetType: targetType)
        broadcastVC.destinationToUnwindBackAfterFinish = destinationToUnwindBackAfterFinish
        broadcastVC.modalPresentationStyle = .fullScreen
        source.present(broadcastVC, animated: true, completion: nil)
        
    }
    
    override func openLiveStreamPlayer(from source: AmityViewController, postId: String, streamId: String) {
        
        let playerVC = LiveStreamPlayerViewController(streamIdToWatch: streamId)
        source.present(playerVC, animated: true, completion: nil)
        
    }
    
}
```

2. Set the custom event handler for `AmityUIKit`.
```swift
AmityUIKitManager.set(eventHandler: CustomEventHandler())
```

# App Permissions 

`LiveStreamBroadcastViewController` requires these permissions: 
1. Camera Permission - to broadcast live stream video
1. Microphone Permission - to broadcast live stream audio 

After `LiveStreamBroadcastViewController` is presented, it will prompt to ask permission automatically if needed. You must include these permission keys in your app’s Info.plist file: 
1. NSCameraUsageDescription 
1. NSMicrophoneUsageDescription