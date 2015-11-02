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
1. User clicks the My Profile button on the Home Page
2. App displays the user's Profile page
3. User clicks the Edit button
4. App displays the profile information as editable text
5. User updates the profile information and clicks the Save button
6. App returns to the static Profile page, now showing the updated information

###### Exceptions

###### Qualities

###### Constraints
The user is unable to change their email

###### Related Artifacts
US10.01.01, [Test case "testEditProfile"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/ConfigurationTests.java)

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
1. User clicks the My Profile button on the Home Page
2. App displays the user's Profile page
3. User clicks the Edit button
4. App displays the profile information as editable text
5. User selects option to Enable Photo Downloading and to save this change
6. App returns to the user's profile page, where Photo Download is shown as enabled 

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US10.02.01, [Test case "testEnablePhotoDownload"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/ConfigurationTests.java)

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
1. User clicks the My Profile button on the Home Page
2. App displays the user's Profile page
3. User clicks the Edit button
4. App displays the profile information as editable text
5. User selects option to Disable Photo Downloading and to save this change
6. App returns to the user's profile page, where Photo Download is shown as disabled

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US10.02.01, [Test case "testDisablePhotoDownload"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/ConfigurationTests.java)