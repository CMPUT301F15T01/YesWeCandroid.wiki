## Case: Set Default Geolocation For Trinkets

###### Name
SetDefaultTrinketGeolocation

###### Participating Actors
Owner

###### Goal
Set a default geolocation in latitude/longitude that will automatically be assigned to a Trinket when it is created.

###### Trigger
Owner wants to set the default geolocation for their trinkets

###### Precondition
Owner has a profile and is logged in, owner knows what they want their default geolocation to be

###### Postcondition
The default geolocation is set and shown in the owner's profile.  When the owner creates a new trinket it's geolocation is shown as being the default geolocation.

###### Basic Flow
1. Owner is viewing their profile and clicks the "Edit" button  
2. App displays the fields they can edit related to their profile, including fields for "Latitude" and "Longitude"  
3. Owner enters the latitude and longitude they want to be set as the default geolocation for their trinkets  
4. Owner clicks the "Save" button  
5. App returns owner to their profile.  The new default geolocation is displayed.  

###### Related Artifacts  
US11.01.01, [Test case "testSetDefaultTrinketGeolocation"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/GeolocationTests.java)

***

## Case: Use GPS To Determine Geolocation

###### Name
DetermineGeolocation

###### Participating Actors
Owner

###### Goal
Determine geolocation using the phone's GPS

###### Trigger
Owner wants to find out what their geolocation is

###### Precondition
Owner has a profile and is logged in, owner's phone has GPS capabilities

###### Postcondition
The geolocation is displayed to the owner

###### Basic Flow
1. Owner is viewing their profile  
2. App displays the geolocation (as determined by the phone's GPS) to the user in latitude and longitude under the "Current Location" heading  

###### Related Artifacts  
US11.03.01, [Test case "testDetermineGeolocation"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/GeolocationTests.java)

***

## Case: Specify Geolocation of a Item

###### Name:
EditGeolocationOfTrinket

###### Participating Actors
Owner

###### Goal
Edit the geolocation of a trinket in the owner's inventory

###### Trigger
Owner wants change the geolocation of a trinket in their inventory

###### Precondition
Owner has a profile and is logged in, there is an item in the user's inventory

###### Postcondition
Item's geolocation is updated on the app

###### Basic Flow
1. User selects an item from their inventory
2. App displays all information the owner has entered about the item
3. User selects Edit Item option
4. App displays item's information in an editable format
5. User changes the "Latitude" and "Longitude" field values to specify the item's new geolocation and clicks the save button
6. The app returns to the static profile of the item, now showing its new information

###### Related Artifacts
US11.04.01, US01.04.01, US01.01.01, [Test case "testEditGeolocationOfTrinket"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/GeolocationTests.java)

***

## Case: Search Items By Geolocation

###### Name
SearchForItemsByGeolocation

###### Participating Actors
Owner

###### Goal
Search for trinkets within a certain distance from owner's current geolocation

###### Trigger
Owner only wants to find/trade for items within a convenient distance from themselves

###### Precondition
Owner has a profile and is logged in, owner knows how far away trinkets they want to find are

###### Postcondition
Trinkets in the application that are located within the specified distance are displayed to the user

###### Basic Flow
1. Owner is viewing a Friend's Inventory or all Inventories
2. Owner selects geolocation radius from the spinner under the search bar and to the left
3. Owner clicks the Filter button
4. System returns all items within radius to owner

###### Related Artifacts  
US11.02.01, [Test case "testSearchForItemsByGeolocation"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/GeolocationTests.java)