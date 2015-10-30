## Case: Track a Friend

###### Name
TrackFriends

###### Participating Actors
Owner

###### Goal
Track people that the owner knows by adding a textual user name

###### Trigger
Owner goes to their profile and chooses to track a friend

###### Precondition
Owner has a profile and is logged in, and is friends with the friend they would like to track.

###### Postcondition
Dialog appears saying friend has been successfully added to be tracked.  Friend is now listed under "friends" and can be tracked.

###### Basic Flow
1. From the Home Page, owner clicks My Profile->Friends
2. Owner enters the textual user name of the friend that the owner would like to track into the Track Friends input box
3. Owner clicks the Track Friend button
4. Dialog appears saying that the friend has successfully been tracked
5. Accept dialog saying friend has been successfully tracked

###### Exceptions
(2) That user name entered has a typo.

(2.1) Dialog will display an error message, prompting owner to check for typo

(2.2) Owner is returned to re enter user name, or directed to screen to add a new friend

###### Related Artifacts
US02.01.01, test case "testHasTrackedFriendsList", "testHasTrackedFriends", "testNumberOfTrackedFriends", "testAddTrackedFriend", "testRemoveTrackedFriend"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java

***

## Case: Add a Friend

###### Name
AddFriend

###### Participating Actors
Owner

###### Goal
Add a friend to friends list

###### Trigger
Owner goes to profile and selects "add friend"

###### Precondition
Owner has a profile and is logged in

###### Postcondition
Dialog appears saying friend has been successfully added

###### Basic Flow
1. From the Home Page, owner clicks My Profile->Friends
2. Owner enters the username into the Find Friend input box 
3. Owner clicks the Find Friend button
4. Dialog appears prompting owner to confirm to add the entered username as a friend
6. Owner confirms
7. Dialog appears notifying owner that friend has been added

###### Exceptions
(2) Username entered is not valid

(2.1) Dialog appears notifying owner that the entered username was not valid

(2.2) Owner is directed back to the Add Friend page

(6) Owner presses cancel

(6.1) Owner is directed to their Add Friend page, friend is not added

###### Related Artifacts
US02.02.01, test case "testHasFriendsList", "testAddFriend"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java

***

## Case: Remove a Friend

###### Name
RemoveFriend

###### Participating Actors
Owner

###### Goal
Remove a friend from the friends list

###### Trigger
Owner goes to profile and selects "remove friend"

###### Precondition
Owner has a profile and is logged in

###### Postcondition
Dialog appears saying friend has been successfully removed

###### Basic Flow
1. Owner goes to profile -> friends -> remove friend
2. Enter the user name of the friend that you would like to remove
3. Owner presses "Remove Friend"
4. Dialog appears prompting owner to confirm to remove the friend with the entered username
6. Owner selects "Confirm"
7. Dialog appears notifying owner that friend has been removed

###### Exceptions
(2) Username entered is not valid

(2.1) Dialog appears notifying owner that the entered username was not valid

(2.2) Owner is directed back to the Remove Friend page

(6) Owner presses cancel

(6.1) Owner is directed to their Remove Friend page, friend is not removed

###### Related Artifacts
US02.03.01, test case "testHasFriendsList", "testRemoveFriend"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java

***

###### Name
MakeProfile

###### Participating Actors
Owner

###### Goal
Create a profile that will be able to be viewed by friends

###### Trigger
Owner navigates to their profile, but has not yet filled out any information

###### Precondition
Owner is logged in

###### Postcondition
Owner has created a profile

###### Basic Flow
1. Owner navigates to their profile
2. System informs them that they do not have any profile information and directs them to fill it in
3. Owner fills in their profile information including contact information and city, then chooses to save
4. System dialog asks the owner to confirm their information
5. Owner confirms information
6. System stores profile information

###### Exceptions
(2) Owner chooses to exit profile

(2.1) System does not get any information to save in profile

(2.2) Owner is directed back to the main screen of the app

###### Related Artifacts
US02.03.01 test case "testHasProfile", "testContactInformation", "testCityInformation"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java

***

###### Name
DeleteProfile

###### Participating Actors
Owner

###### Goal
Delete profile information

###### Trigger
Owner navigates to their profile, and chooses to delete their information

###### Precondition
Owner is logged in and has a profile

###### Postcondition
Owner has removed the information in their profile

###### Basic Flow
1. Owner navigates to their profile
2. Owner requests to delete profile information
3. System opens up the fields to be deleted
4. Owner selects the appropriate fields, and chooses delete
4. System dialog asks the owner to confirm deletion
5. Owner confirms information
6. System removes profile information

###### Exceptions
(2) Owner chooses to exit profile

(2.1) System does not delete information

(2.2) System keeps the original profile information

(2.3) Owner is returned to their profile

(4) Owner chooses to exit profile

(4.1) System does not get delete any information from profile

(4.2) System keeps the original profile information

(4.3) Owner is returned to their profile

###### Related Artifacts
US02.04.01 test case "testHasProfile", "testRemoveContactInformation", "testRemoveCityInformation"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java

***

###### Name
ViewFriendsProfile

###### Participating Actors
Owner, Borrower

###### Goal
For the owner or borrower to be able to view the profile of any of their friends.

###### Trigger
The owner or borrower goes to their friends list and selects the username of the friend whose profile they would like to view

###### Precondition
Owner/Borrower has a profile and is logged in

###### Postcondition
Owner/Borrower was able to successfully view the profile of someone who is a "friend"

###### Basic Flow
1. Owner/Borrower navigates to their profile, and selects their friends list
2. System brings up list of owner/borrower's friends
3. Owner/borrower selects the username of the friend whose profile they want to view
4. System navigates to the profile of the selected friend
5. Owner/borrower is able to view the profile of the selected friend

###### Exceptions
(1) Owner/Borrower does not have any friends, therefore cannot view their profile
(1.1) Dialog informs owner/borrower that they need to have friends in order to view a profile
(1.2) Owner/borrower returned to their profile
(4) The selected friend has not filled out their profile, therefore the owner/borrower cannot view their friends profile
(4.1) The system directs the owner/borrower back to their own profile

###### Related Artifacts
US02.05.01 test case "testFriendHasProfile"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java
