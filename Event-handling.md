# Custom event handler

There are many pages and actions on AmityUIKit. Pages can be nested inside others and it would be hard for overriding events on the nested pages. In order to solve this problem, we provide EkoEventHandler which is a behavior controller for actions that happen in UIKit.

# Supported events

| Event | Parameter | Condition |
| ------------- | ------------- | ------------- |
| communityDidTap | communityId | community avatar or community display name is tapped |
| userDidTap | userId | user avatar or user display name is tapped |
| editUserDidTap | userId | edit user button is tapped |
| postDidtap | postId | post or comment on social feed is tapped |
| editPostDidTap | postId | edit post button is tapped |
| channelDidTap | channelId | user channel list or user chat button is tapped |
| communityChannelDidTap | channelId | n/a |


###  Example
When a user clicks on the user profile avatar at the post creator area, UIKit will open User profile page.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-MX6l-BBaEWfUmnDrh1O%2F-MX6l92U7B6vflWqP1_Y%2Fimage%20(36).png?alt=media&token=d3977185-6e30-4f02-bc2e-b2dadf1066bf)

However, you can intercept the event and define your own logic following the example below.