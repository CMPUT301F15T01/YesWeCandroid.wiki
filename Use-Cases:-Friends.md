## Case: Track a Friend

###### Name
TrackFriend

###### Participating Actors
Owner

###### Goal
Track people that the owner knows by adding a textual user name

###### Trigger
Owner goes to their friends and goes to a friends profile

###### Precondition
Owner has a profile and is logged in, and is friends with the friend they would like to track.

###### Postcondition
Radio button shows friend as tracked. Friend is now listed in the tracked friends.

###### Basic Flow
1. From the Home Page, owner clicks Friends button
2. Owner clicks on the name of the friend they would like to track
3. System navigates to the friends profile
5. Owner clicks the radio button to set the friend as tracked
4. Radio button shows friend as tracked
5. Friend is now added under tracked friends as well as friends

###### Exceptions   

###### Related Artifacts
US02.01.01, [Test case "testTrackFriendUI"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java)

***

## Case: Add a Friend

###### Name
AddFriend

###### Participating Actors
Owner

###### Goal
Add a friend to friends list

###### Trigger
Owner goes to friends list and enters the name of the friend they want to add, then clicks "find friend"

###### Precondition
Owner has a profile and is logged in

###### Postcondition
Friend appears in friends list

###### Basic Flow
1. From the Home Page, owner clicks Friends
2. Owner enters the username into the Find Friend input box 
3. Owner clicks the Find Friend button
4. The friend is added and appears in the friends list


###### Exceptions
(2) Username entered is already in friends list

(2.1) duplicate friend is not added   

###### Related Artifacts
US02.02.01, [Test case "testAddFriendUI"] (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java)

***

## Case: Remove a Friend

###### Name
RemoveFriend

###### Participating Actors
Owner

###### Goal
Remove a friend from the friends list

###### Trigger
Owner goes to friends list and clicks on friends name, the selects "remove friend" in the friends profile   

###### Precondition
Owner has a profile and is logged in

###### Postcondition
Friend is removed from friends list, and owner is directed back to friends list   

###### Basic Flow
1. From the Home Page, owner clicks Friends
2. Owner clicks on the friend in the friend list that they want to remove
3. App displays the friends profile   
4. Owner clicks "remove friend"   
6. Friend is removed from friends list   
7. Owner is directed back to friends list   

###### Exceptions   

###### Related Artifacts
US02.03.01, [Test case "testRemoveFriendUI"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java)

***

## Case: View Profile

###### Name
ViewProfile

###### Participating Actors
Owner

###### Goal
Owner views their profile

###### Trigger
Owner selects "profile" from homepage   

###### Precondition
Owner is logged in

###### Postcondition
Owner viewed profile

###### Basic Flow
1. Owner selects "profile" button from the Home Page
2. App directs owner to their profile 

###### Exceptions

###### Related Artifacts
US02.04.01, [Test case "testViewProfileUI"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java)

***

## Case: View a Friend's Profile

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
1. User selects the "Friends" button from the Home Page
2. App displays a list of the user's friends
3. User clicks a friend's username from the list
4. App displays the friend's profile   

###### Exceptions
(2) Owner/Borrower does not have any friends, therefore cannot view their profile

###### Related Artifacts
US02.05.01, [Test case "testViewFriendProfileUI"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/FriendsTests.java)