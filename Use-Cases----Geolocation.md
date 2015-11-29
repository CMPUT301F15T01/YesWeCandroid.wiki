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
US11.01.01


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
US11.03.01