## Case: Attach New Photograph

###### Name
AttachNewPhotograph

###### Participating Actors
Owner

###### Goal
Take a new photograph with the camera and add it to an trinket’s profile.

###### Trigger
Owner wishes to take a picture and add it to an trinket's profile.

###### Precondition
Owner is registered and logged in. Owner owns an trinket and is on the add or edit trinket page of the trinket in question.

###### Postcondition
Photograph is attached to the trinket.

###### Basic Flow
1. Owner is in the Add or Edit Trinket page and clicks the Take Picture button
2. App open the camera and prompts the user to take a picture
3. Owner takes a picture
4. App plays animation to inform user the picture was taken
5. Owner confirms the picture is as desired
6. App returns to the Add or Edit Trinket page
7. Owner clicks save
8. App attaches photograph to trinket

###### Exceptions
(8) Size of Photo is greater than 65536 bytes

(8.1) App compresses photo and proceeds

###### Related Artifacts
US06.01.01, [Test case "testAttachPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Attach Existing Photograph

###### Name
AttachExistingPhotograph

###### Participating Actors
Owner

###### Goal
Add an existing photograph to an trinket’s profile.

###### Trigger
Owner wishes to add an existing photograph to an trinket's profile.

###### Precondition
Owner is registered and logged in. Owner owns an trinket and is on the add or edit trinket page of the trinket in question.

###### Postcondition
Photograph is attached to the trinket.

###### Basic Flow
1. Owner is in the Add or Edit Trinket page and clicks the Picture Library button
2. App open the picture library and prompts the user to select a picture
3. Owner selects a picture
4. App returns to the Add or Edit Trinket page
5. Owner clicks save
6. App attaches photograph to trinket

###### Exceptions
(8) Size of Photo is greater than 65536 bytes

(8.1) App compresses photo and proceeds

###### Related Artifacts
US06.01.01, [Test case "testAttachPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: View Photograph

###### Name
ViewPhotograph

###### Participating Actors
Owner

###### Goal
View photograph on an trinket’s profile.

###### Trigger
Owner wishes to view a photograph attached to an trinket.

###### Precondition
Owner is registered and logged in. Owner owns trinket and has made a profile for the trinket already. The owner is the inventory page. At least one photograph is in the trinket's profile.

###### Postcondition
All photographs attached to the trinket are visible to owner.

###### Basic Flow
1. Owner selects an trinket from the inventory
2. App displays the trinket details, including all pictures attached to the trinket

###### Exceptions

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
Sysadmin is registered and logged in. Photograph is uploaded on trinket's profile.

###### Postcondition
Photograph's size is visible to owner.

###### Basic Flow
1. Sysadmin selects trinket to view pictures of
2. App displays the profile of the trinket
3. Sysadmin opts to edit the trinket
4. App displays the profile of the trinket in editable form along with photographs and their size

###### Exceptions

###### Constraints
Image file must be under 65536 bytes.

###### Related Artifacts:
US06.04.01, [Test case "testConstrainPhotographSize"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Delete Trinket Photos

###### Name
DeleteItemPhotos

###### Participating Actors
Owner

###### Goal
Owner will delete a photograph attached to an trinket.

###### Trigger
Owner wishes to delete a photograph attached to an trinket.

###### Precondition
Trinket profile has at least one photograph. Owner is on the add or edit trinket page of the trinket in question.

###### Postcondition
Trinket no longer has the photograph attached to it has been deleted.

###### Basic Flow
1. Owner is in the Add or Edit Trinket page and selects the picture they wish to delete
2. App prompts user to confirm
3. Owner confirms
4. App removes photograph from trinket

###### Exceptions
(3) Owner cancels

(3.1) App return to the Add or Edit Trinket page

###### Related Artifacts:
US06.03.01, [Test case "testDeletePhotoGraph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Manually Choose Photos to Download If Photo Download Disabled

###### Name
ManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled

###### Participating Actors
Borrower

###### Goal
Borrower will download an trinket's photo so that it is visible to them.

###### Trigger
Borrower wants to view an trinket's photo if photo download is disabled.

###### Precondition
Borrower is registered and logged in. Borrower is on trinket in question's profile page.

###### Postcondition
Borrower is able to view an trinket's photo even though photo download is disabled.

###### Basic Flow
1. Borrower selects trinket placeholder photo
2. App downloads photo and displays to borrower

###### Exceptions
2. App is unable to download photo
4.1 App notifies borrower that download was unsuccessful

###### Related Artifacts:
US06.05.01, [Test case "testManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Disable Photo Download

###### Name
DisablePhotoDownload

###### Participating Actors
Borrower

###### Goal
Prevent the app from downloading photographs attached to trinkets by default.

###### Trigger
Borrower doesn't want to downloading trinket photographs.

###### Precondition
Borrower is registered and logged in. They are on the settings page and photo download is enabled.

###### Postcondition
App does not download photographs attached to trinkets by default anymore.

###### Basic Flow
1. Borrower selects option to disable photo download
2. App changes setting

###### Exceptions

###### Related Artifacts:
US06.05.01, [Test case "testDisablePhotoDownload"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)