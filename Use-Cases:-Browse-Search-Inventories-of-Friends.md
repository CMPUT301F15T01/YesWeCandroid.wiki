## Case: Search Inventories of Friends

###### Name
SearchInventoriesOfFriends

###### Participating Actors
Borrower, Friend

###### Goal
To search through the inventories of friends.

###### Trigger
The borrower wishes to search through the items in their friends' inventories.

###### Precondition
The borrower has a profile, is logged in, and has one or more friend.

###### Postcondition
The borrower was able to search through their friends' inventories.

###### Basic Flow
1. Borrower navigates to Browse -> Friends
2. App displays the Borrower's friends to the borrower
3. Borrower selects a Friend to view the inventory of OR Borrower chooses to view all inventories. 
4. App displays the inventory of the selected friend(s)

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower

(2.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.01, [Test case "testSearchInventoriesOfFriends"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/BrowseSearchInventoriesOfFriendsTest.java)

***

## Case: Search Inventories of Friends by Category

###### Name
SearchInventoriesOfFriendsByCategory

###### Participating Actors
Borrower, Friend

###### Goal
To search through items of a specific category in the inventories of friends.

###### Trigger
The borrower wishes to search through the items from a specific category that are in their friend's inventories.

###### Precondition
The borrower has a profile, is logged in, and has one or more friend.

###### Postcondition
The borrower was able to browse through all and only the items that were from their selected category and in their friends' inventories.

###### Basic Flow
1. Borrower navigates to Browse -> Friends
2. App displays the Borrower's friends to the borrower
3. Borrower selects a Friend to view the inventory of OR Borrower chooses to view all inventories. 
4. App displays the inventory of the selected friend(s)
5. Borrower selects category from menu
6. Borrower is shown screen of all items in selected friends' inventories that are in the specified category

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower

(2.1) Message is show to inform the user that no items matched their criteria

(4) No friends have any items in their inventory that are in the specified category and are viewable by the borrower

(4.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.02, [Test case "testSearchInventoriesOfFriendsByCategory"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/BrowseSearchInventoriesOfFriendsTest.java)

***

## Case: Search Inventories of Friends by Textual Query

###### Name
SearchInventoriesOfFriendsByTextualQuery

###### Participating Actors
Borrower, Friend

###### Goal
To search through the inventories of friends using a textual query.

###### Trigger
The borrower wishes to search through the items in their friends inventories using a textual query.

###### Precondition
The borrower has a profile, is logged in, and has one or more friend.

###### Postcondition
The borrower was able to browse through all and only the items that matching their query and in their friends' inventories.

###### Basic Flow
1. Borrower navigates to Browse -> Friends
2. App displays the Borrower's friends to the borrower
3. Borrower selects a Friend to view the inventory of OR Borrower chooses to view all inventories. 
4. App displays the inventory of the selected friend(s)
5. Borrower enters textual query into search bar
6. Borrower is shown screen of all items in friends' inventories that match any part of the textual query

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower

(2.1) Message is show to inform the user that no items matched their criteria

(4) No friends have any items in their inventory that match any part of the textual query and are viewable by the borrower

(4.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.03, [Test case "testSearchInventoriesOfFriendsByTextualQuery"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/BrowseSearchInventoriesOfFriendsTest.java)

***

## Case: Shared Items Are Searchable by Friends

###### Name
SharedItemsAreSearchableByFriends

###### Participating Actors
Owner, Friend

###### Goal
To let all friends of an owner search through all publicly shared items in the owner's inventory.

###### Trigger
An owner wishes to allow friends to search through their inventory.

###### Precondition
The borrower has a profile, is logged in, and has one or more item.

###### Postcondition
All friends of the owner can search for and browse publicly shared items in the owner's inventory.

###### Basic Flow
1. Owner selects item from their inventory
2. App displays information about the item, including whether or not it's currently visible to friends through it's share status
3. Owner presses the edit button
4. App displays information about the item in an editable format
5. Owner changes the share attribute to make the item visible to friends
6. Dialog box appears and informs the owner that the share status has been successfully changed
7. Owner dismissed the dialog box
8. App returns to displaying static information in a non editable format

###### Exceptions
(6) Share status could not be changed

(6.1) Owner is shown dialog box that informs them that the share status could not be changed

(6.2) Owner dismissed the dialog box

(6.3) App returns to displaying static information in a non editable format

###### Related Artifacts
US03.02.01, [Test case "testSharedItemsAreSearchableByFriends"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/BrowseSearchInventoriesOfFriendsTest.java)