This User profile page can support the Follow feature and User Privacy feature.

There are two views for the user profile page.

### 1. User's own profile

This view allows the user to see his own user profile detail and his own user feed, there are two  state user can see.

**Default state :** Allows user to see his own following user counter and Follower user counter.
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McwKcsLKlO6oU8WvkX7%2F-McwapBLNhCH0xQS6kw-%2Fimage.png?alt=media&token=196528de-7f04-48dd-a1ed-52939eed9052)

**Request pending state :** Allows user to see his own following user counter, Follower user counter, and also the follow request he received.
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-McwKcsLKlO6oU8WvkX7%2F-McwbsESN27wYVYUySpp%2Fimage.png?alt=media&token=8e6194e1-ac7b-4e11-898b-a7892939c643)

# Features
| Feature | Description |
| ------------- | ------------- |
| Follower counter | Shows the total count of followers. It will redirect to [Following / Follower user list page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Following-and-Follower-user-list-page) when clicked. |
| Following counter | Shows the total count of users that you're following. It will redirect to [Following / Follower user list page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Following-and-Follower-user-list-page) when clicked. |
| Pending follow request section | If you have pending follow requests from other users, you will see the pending request section. It will redirect to [Follow request page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Follow-request-page) when clicked. |
| Edit user profile | It will redirect to [User profile edit page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/User-profile-edit-page) when clicked. |

# Components
* User feed

### 2. Other user's profile

This view allows the user to see other user's profile detail and their user feed. There are two states user can see.

In the other user view , UIKIT has two main views that support the Follow user connection and the User privacy view.

Default state : Allows user to see the connection between the current user and the target user profile.

If the current user is NOT connected to the viewing user and Private setting is Public, the **Follow** button shows.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-Mcwk64hWfrmL3VQa9VC%2F-Mcy7GKmkkFZwYympaJW%2Fimage.png?alt=media&token=84cf538c-5544-4916-a611-3668ff87d119)

If the current user is connected to the viewing user and Private setting is Public, **Follow** button will not show
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-Mcwk64hWfrmL3VQa9VC%2F-Mcy9WLHANMVcu5ZmZPS%2Fimage.png?alt=media&token=38bfa431-7d58-40bc-9957-4849b38128f1)

If the current user is NOT connected to the viewing user and Private setting is Private, User feed is not shown.
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-Mcwk64hWfrmL3VQa9VC%2F-McyBUJfsl0GfRgg5P_P%2Fimage.png?alt=media&token=e154d79e-4a42-490c-8221-f7321261d96d)

If the current user has send request to the viewing user and Private setting is Private, **Cancel request **is shown if user has pending request and waiting for the request to be accept
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-legacy-files/o/assets%2F-MX0mOAVWkotGme0iRzu%2F-Mcwk64hWfrmL3VQa9VC%2F-McyC5CvyWWy2WwlIANe%2Fimage.png?alt=media&token=e29aaaa3-7dfc-4fe3-981f-9a0e808d3092)

# Features

| Feature | Description |
| ------------- | ------------- |
| Follow button | When clicked, the system will make a connection with the User. <br> If the Connection method = with request, system will change to cancel pending state. |
| Cancel request button | When clicked, follow request will be canceled |
| Follower counter| Shows the total count of followers. It will redirect to [Following / Follower user list page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Following-and-Follower-user-list-page) when clicked |
| Following counter | Shows the total count of users that you're following. It will redirect to to [Following / Follower user list page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Following-and-Follower-user-list-page) when clicked. |
| Pending follow request section | If you have pending follow requests from other users, you will see the pending request section. It will redirect to [Follow request page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/Follow-request-page) when clicked. |
| Edit user profile | It will redirect to [User profile page](https://github.com/AmityCo/Amity-Social-Cloud-UIKit-iOS-OpenSource/wiki/User-profile-page) when clicked. |
| User feed (Private view) | If a connection was not established, the user profile and the Private setting is Private. |

# Components
* User feed