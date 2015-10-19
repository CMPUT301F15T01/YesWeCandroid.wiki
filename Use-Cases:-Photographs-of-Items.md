# Photographs of Items

###Name: 
AttatchPhotograph 
###Actors: 
Owner
###Goals: 
Attach photograph to an Item’s profile 
###Trigger: 
Owner wishes to give more detail about the item with a photograph
###PreCondition: 
Owner is registered and logged in. Owner owns item and has made a profile for the item already. The owner is on the Item’s profile page. 
###PostCondition: 
Photograph is uploaded and visible on the Item’s profile page 
###Basic Flow: 
1. Owner clicks button to upload photo
2. App prompts Owner to either (2.1) Take a picture or (2.2) Use an existing picture from the owner’s library.
3. (2.1)  Owner takes a picture - go to step 3
4. (2.2) Owner chooses photo from library - go to step 4 
5. App prompts owner to confirm or retake the picture 
6. Owner confirms photo - go to 4
7. Owner wants to retake photo - go to 2.1
8. App verifies that size of photo < 65536 bytes
9. App uploads the picture to be visible from the item’s profile page.  

###Exceptions: 
Owner’s phone has no camera  - or camera functionality is unavailable on the app. - the owner gets only choice of existing photos or they get notified that there can be no photo uploads. (What to do?) 
(4.1) Size of Photo too large - ask the owner to retake photo at lower resolution, return to step 2.1  

###Qualities: 

###Constraints: 
image file to be under 65536 bytes

###Related Artifacts: 
US06.01.01
[Test Case: PhotographsOfItemsTests.testAttatchPhotoGraph](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

*** 

###Name: 
ViewPhotograph 
###Actors: 
Owner
###Goals: 
View photograph to an Item’s profile 
###Trigger: 
Owner wishes to view item's photograph
###PreCondition: 
Owner is registered and logged in. Owner owns item and has made a profile for the item already. The owner is on the Item’s profile page. Photograph is uploaded on item's profile 
###PostCondition: 
Photograph is visible to owner
###Basic Flow: 
1. Owner selects picture to view
2. App displays picture of item 

###Exceptions: 

###Qualities: 

###Constraints: 
image file to be under 65536 bytes

###Related Artifacts: 
US06.02.01
[Test Case: PhotographsOfItemsTests.testViewPhotograph()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)
***
###Name: 
ConstrainPhotographSize 
###Actors: 
Sysadmin
###Goals: 
Ensure that photograph is less than 65536 bytes in size. 
###Trigger: 
Sysadmin views photographs properties. 
###PreCondition: 
Sysadmin is registered and logged in. Photograph is uploaded on item's profile 
###PostCondition: 
Photograph's size is visible to owner. 
###Basic Flow: 
1. Sysadmin selects picture to view
2. App displays picture of item 
3. Sysadmin selects option to view properties 
4. App displays the photograph's properties (including size) 

###Exceptions: 

###Qualities: 

###Constraints: 
image file to be under 65536 bytes

###Related Artifacts: 
US06.04.01
[Test Case: PhotographsOfItemsTests.testConstrainPhotographSize](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

###Name: 
DeleteItemPhotos

###Actors: 
Owner 

###Goals: 
Owner will delete poor image of item

###Trigger: 
Current image is blurry/incorrect/poor quality.

###PreCondition: 
Item profile already has poor image. Owner is on item page 

###PostCondition: 
Item photo has been deleted

###Basic Flow: 
1. Owner clicks button to edit item profile.
1. App opens editable screen
1. Owner selects option to delete current photo 
1. App prompts owner to confirm photo deletion 
1. Owner says yes - go to step 5 
1. Owner says no - stop the use case
1. App deletes the photo and returns the generic photo placeholder image into its place

###Exceptions:

###Qualities: 
This use case can be combined with previous to make the ‘retake’ photo option available. 

###Constraints:  

###Related Artifacts: 
US06.03.01
[Test Case: PhotographsOfItemsTests.testDeletePhotoGraph()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)
***

###Name: 
ManuallyChoosePhotosToDownloadIfPhotoDownloadDisabled
###Actors: 
Borrower
###Goals: 
Borrower wants to choose which photos to download if photo download is disabled.  
###Trigger: 
Selecting photos
###PreCondition: 
Borrower is registered and logged in. They are on the item's profile page, where the photos are showing

###PostCondition: 
Borrower has downloaded the photos he has chosen.  

###Basic Flow:
1. Borrower selects option to choose which photos to download. 
1. App opens photo selection page. 
1. Borrower selects the photos they want to download
1. App downloads and saves photo to borrowers photographs collection.
1. App displays message of download success.    

###Exceptions:
4. User doesn't have enough memory to save photos
4.1 App notifies user of insufficient memory and exits operation.

###Qualities: 

###Constraints:  

###Related Artifacts: 
US06.05.01
[Test Case: PhotographsOfItemsTests.testEnablePhotoDownload](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)

***

###Name: 
DisablePhotoDownload 
###Actors: 
Borrower
###Goals: 
Borrower doesn’t want to waste data on downloading sub-par photos 
###Trigger: 
'Toggle-able' option in settings  
###PreCondition: 
Borrower is registered and logged in. They are on their app’s settings page and photo download is enabled. 
###PostCondition: 
They are able to disable the photo download setting 

###Basic Flow:
1. Borrower selects option to disable photo download
1. App responds with prompt saying that photo download has been disabled 
1. App changes setting.  

###Exceptions:

###Qualities: 

###Constraints:  

###Related Artifacts: 
US06.05.01
[Test Case: PhotographsOfItemsTests.testDisablePhotoDownload()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/PhotographsOfItemsTests.java)