## Case: Attach New Photograph

###### Name
AttachNewPhotograph

###### Participating Actors
Owner

###### Goal
Take a new photograph with the camera and add it to an item’s profile.

###### Trigger
Owner wishes to take a picture and add it to an item's profile.

###### Precondition
Owner is registered and logged in. Owner owns an item and is on the add or edit item page of the item in question.

###### Postcondition
Photograph is attached to the item.

###### Basic Flow
1. Owner is in the Add or Edit Item page and clicks the Take Picture button
2. App open the camera and prompts the user to take a picture
3. Owner takes a picture
4. App prompts owner to confirm or retake the picture
5. Owner confirms
6. App returns to the Add or Edit Item page
7. Owner clicks save
8. App attaches photograph to item

###### Exceptions
(6) Size of Photo is greater than 65536 bytes

(6.1) App informs user that photo is too large and returns to the Add or Edit Item page

###### Related Artifacts
US06.01.01, [Test case "testAttachPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Attach Existing Photograph

###### Name
AttachExistingPhotograph

###### Participating Actors
Owner

###### Goal
Add an existing photograph to an item’s profile.

###### Trigger
Owner wishes to add an existing photograph to an item's profile.

###### Precondition
Owner is registered and logged in. Owner owns an item and is on the add or edit item page of the item in question.

###### Postcondition
Photograph is attached to the item.

###### Basic Flow
1. Owner is in the Add or Edit Item page and clicks the Picture Library button
2. App open the picture library and prompts the user to select a picture
3. Owner selects a picture
4. App returns to the Add or Edit Item page
5. Owner clicks save
6. App attaches photograph to item

###### Exceptions
(6) Size of Photo is greater than 65536 bytes

(6.1) App informs user that photo is too large and returns to the Add or Edit Item page

###### Related Artifacts
US06.01.01, [Test case "testAttachPhotograph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: View Photograph

###### Name
ViewPhotograph

###### Participating Actors
Owner

###### Goal
View photograph on an item’s profile.

###### Trigger
Owner wishes to view a photograph attached to an item.

###### Precondition
Owner is registered and logged in. Owner owns item and has made a profile for the item already. The owner is the inventory page. At least one photograph is in the item's profile.

###### Postcondition
All photographs attached to the item are visible to owner.

###### Basic Flow
1. Owner selects an item from the inventory
2. App displays the item details, including all pictures attached to the item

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
Sysadmin is registered and logged in. Photograph is uploaded on item's profile.

###### Postcondition
Photograph's size is visible to owner.

###### Basic Flow
1. Sysadmin selects picture to view
2. App displays picture of item
3. Sysadmin selects option to view properties
4. App displays the photograph's properties (including size)

###### Exceptions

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
Owner will delete a photograph attached to an item.

###### Trigger
Owner wishes to delete a photograph attached to an item.

###### Precondition
Item profile has at least one photograph. Owner is on the add or edit item page of the item in question.

###### Postcondition
Item no longer has the photograph attached to it has been deleted.

###### Basic Flow
1. Owner is in the Add or Edit Item page and clicks the Delete Picture button
2. App informs owner photo has been removed
5. Owner clicks save
6. App removes photograph from item

###### Exceptions

###### Related Artifacts:
US06.03.01, [Test case "testDeletePhotoGraph"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

## Case: Manually Choose Photos to Download If Photo Download Disabled

###### Name
ManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled

###### Participating Actors
Borrower

###### Goal
Borrower will download an item's photo so that it is visible to them.

###### Trigger
Borrower wants to view an item's photo if photo download is disabled.

###### Precondition
Borrower is registered and logged in. Borrower is on item in question's profile page.

###### Postcondition
Borrower is able to view an item's photo even though photo download is disabled.

###### Basic Flow
1. Borrower selects item placeholder photo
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
Prevent the app from downloading photographs attached to items by default.

###### Trigger
Borrower doesn't want to downloading item photographs.

###### Precondition
Borrower is registered and logged in. They are on the settings page and photo download is enabled.

###### Postcondition
App does not download photographs attached to items by default anymore.

###### Basic Flow
1. Borrower selects option to disable photo download
2. App changes setting

###### Exceptions

###### Related Artifacts:
US06.05.01, [Test case "testDisablePhotoDownload"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)
