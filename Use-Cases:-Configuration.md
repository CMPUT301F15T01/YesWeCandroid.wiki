## Case: Edit Profile

###### Name
EditProfile

###### Actors
User

###### Goals
Edit profile

###### Trigger
User wants to change/update some information about themselves

###### PreCondition
User registered and logged in, has navigated to their profile

###### PostCondition
User's updated profile is saved to the system

###### Basic Flow
1. User clicks the My Profile
2. App opens up the profile in ‘Edit’ mode (a separate page?)
3. User makes necessary changes to their profile (how much should this be expanded?)
4. User selects option to save
5. Application displays message ‘Save Success!’ or something of that sort

###### Exceptions

###### Qualities

###### Constraints
The user is unable to change their email

###### Related Artifacts
US10.01.01
[Test Case: ConfigurationTests.testEditProfile](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/main/java/ca/ualberta/trinkettrader/ConfigurationTests.java)

***

## Case: Enable Photo Downloading

###### Name
EnablePhotoDownload

###### Actors
User

###### Goals
User wants to download photos by default

###### Trigger
'Toggle-able' option in settings

###### PreCondition
User is registered and logged in. They are on their app’s settings page and photo download is disabled.

###### PostCondition
User is able to enable the photo download setting

###### Basic Flow
1. User selects option to enable photo download
2. App responds with prompt saying that photo download may incur extra data usage charges
3. User accepts the messsage
4. App changes setting

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US10.02.01
[Test Case: ConfigurationTests.testEnablePhotoDownload](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/main/java/ca/ualberta/trinkettrader/ConfigurationTests.java)

***

## Case: Disable Photo Downloading

###### Name
DisablePhotoDownload

###### Actors
User

###### Goals
User doesn't want to waste data on downloading sub-par photos

###### Trigger
'Toggle-able' option in settings

###### PreCondition
User is registered and logged in. They are on their app’s settings page and photo download is enabled

###### PostCondition
User is able to disable the photo download setting

###### Basic Flow
1. User selects option to disable photo download
2. App responds with prompt saying that photo download has been disabled
3. App changes setting

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US10.02.01
[Test Case: ConfigurationTests.testDisablePhotoDownload](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/main/java/ca/ualberta/trinkettrader/ConfigurationTests.java)