## Case: Attach Photograph

###### Name
AttachPhotograph

###### Participating Actors
Owner

###### Goal
Attach photograph to an Item’s profile.

###### Trigger
Owner wishes to give more detail about the item with a photograph.

###### Precondition
Owner is registered and logged in. Owner owns item and has made a profile for the item already. The owner is on the Item’s profile page.

###### Postcondition
Photograph is uploaded and visible on the Item’s profile page.

###### Basic Flow
1. Owner clicks button to upload photo
2. App prompts Owner to either (2.1) Take a picture or (2.2) Use an existing picture from the owner’s library
3. (2.1)  Owner takes a picture - go to step 3
4. (2.2) Owner chooses photo from library - go to step 4
5. App prompts owner to confirm or retake the picture
6. Owner confirms photo - go to 4
7. Owner wants to retake photo - go to 2.1
8. App verifies that size of photo < 65536 bytes
9. App uploads the picture to be visible from the item’s profile page

###### Exceptions
(4.1) Size of Photo too large - ask the owner to retake photo at lower resolution, return to step 2.1

###### Qualities

###### Constraints
Image file must be under 65536 bytes.

###### Related Artifacts
US06.01.01, [Test case "testAttachPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: View Photograph

###### Name
ViewPhotograph

###### Participating Actors
Owner

###### Goal
View photograph to an Item’s profile.

###### Trigger
Owner wishes to view item's photograph.

###### Precondition
Owner is registered and logged in. Owner owns item and has made a profile for the item already. The owner is on the Item’s profile page. Photograph is uploaded on item's profile.

###### Postcondition
Photograph is visible to owner.

###### Basic Flow
1. Owner selects picture to view
2. App displays picture of item

###### Exceptions

###### Constraints
Image file must be under 65536 bytes.

###### Related Artifacts:
US06.02.01, [Test case "testViewPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Constrain Photograph Size

###### Name
ConstrainPhotographSize

###### Participating Actors
Sysadmin

###### Goal
Ensure that photograph is less than 65536 bytes in size.

###### Trigger
Sysadmin views photographs properties.

###### Precondition
Sysadmin is registered and logged in. Photograph is uploaded on item's profile.

###### Postcondition
Photograph's size is visible to owner.

###### Basic Flow
1. Sysadmin selects picture to view
2. App displays picture of item
3. Sysadmin selects option to view properties
4. App displays the photograph's properties (including size)

###### Exceptions

###### Qualities

###### Constraints
Image file must be under 65536 bytes.

###### Related Artifacts:
US06.04.01, [Test case "testConstrainPhotographSize"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Delete Item Photos

###### Name
DeleteItemPhotos

###### Participating Actors
Owner

###### Goal
Owner will delete poor image of item.

###### Trigger
Current image is blurry/incorrect/poor quality.

###### Precondition
Item profile already has poor image. Owner is on item page.

###### Postcondition
Item photo has been deleted.

###### Basic Flow
1. Owner clicks button to edit item profile
2. App opens editable screen
3. Owner selects option to delete current photo
4. App prompts owner to confirm photo deletion
5. Owner says yes - go to step 5
6. Owner says no - stop the use case
7. App deletes the photo and returns the generic photo placeholder image into its place

###### Exceptions

###### Qualities
This use case can be combined with previous to make the ‘retake’ photo option available.

###### Constraints

###### Related Artifacts:
US06.03.01, [Test case "testDeletePhotoGraph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Manually Choose Photos to Download If Photo Download Disabled

###### Name
ManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled

###### Participating Actors
Borrower

###### Goal
Borrower wants to choose which photos to download if photo download is disabled.

###### Trigger
Selecting photos.

###### Precondition
Borrower is registered and logged in. They are on the item's profile page, where the photos are showing.

###### Postcondition
Borrower has downloaded the photos he has chosen.

###### Basic Flow
1. Borrower selects option to choose which photos to download
2. App opens photo selection page
3. Borrower selects the photos they want to download
4. App downloads and saves photo to borrowers photographs collection
5. App displays message of download success

###### Exceptions
4. User doesn't have enough memory to save photos
4.1 App notifies user of insufficient memory and exits operation

###### Qualities

###### Constraints

###### Related Artifacts:
US06.05.01, [Test case "testManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Disable Photo Download

###### Name
DisablePhotoDownload

###### Participating Actors
Borrower

###### Goal
Borrower doesn’t want to waste data on downloading sub-par photos.

###### Trigger
'Toggle-able' option in settings.

###### Precondition
Borrower is registered and logged in. They are on their app’s settings page and photo download is enabled.

###### Postcondition
They are able to disable the photo download setting.

###### Basic Flow
1. Borrower selects option to disable photo download
2. App responds with prompt saying that photo download has been disabled
3. App changes setting

###### Exceptions

###### Related Artifacts:
US06.05.01, [Test case "testDisablePhotoDownload"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)
