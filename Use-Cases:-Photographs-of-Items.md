# Photographs of Items

###Name: AttatchAndViewPhotograph 
###Actors: Owner
###Goals: 
Attatch photograph to an Item’s profile 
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
##Exceptions: Owner’s phone has no camera  - or camera functionality is unavailable on the app. - the owner gets only choice of existing photos or they get notified that there can be no photo uploads. (What to do?) 
(4.1) Size of Photo too large - ask the owner to retake photo at lower resolution, return to step 2.1  
##Qualities: 
##Constraints: image file to be under 65536 bytes
##Related Artifacts: US06.01.01, US06.04.01, US06.02.01, US06.03.01
 
###Name: DeleteItemPhotos
###Actors: Owner 
###Goals: Owner will delete poor image of item
###Trigger: Current image is blurry/incorrect/poor quality.
###PreCondition: Item profile already has poor image. Owner is on item page 
###PostCondition: Item photo has been deleted
###Basic Flow: 
1. Owner clicks button to edit item profile.
1. App opens editable screen
1. Owner selects option to delete current photo 
1. App prompts owner to confirm photo deletion 
1. Owner says yes - go to step 5 
1. Owner says no - stop the use case
1. App deletes the photo and returns the generic photo placeholder image into its place
###Exceptions:
###Qualities: This use case can be combined with previous to make the ‘retake’ photo option available. 
###Constraints:  
###Related Artifacts: US06.03.01

###Name: Enable/DisablePhotoDownload 
###Actors: Borrower
###Goals: Borrower doesn’t want to waste data on downloading sub-par photos 
###Trigger: --not sure-- 
###PreCondition: Borrower is registered and logged in. They are on their app’s settings page
###PostCondition: They are able to toggle photo download setting 
###Basic Flow:
1. Borrower selects option to enable/disable photo download
1. If enable: App responds with prompt saying that photo download may incur extra data usage charges 
1. App changes setting.  
###Exceptions:
###Qualities: 
###Constraints:  
###Related Artifacts: US06.05.01

Questions: 
Multiple photos per item or single photo? 
Is the above use case adequate? 
