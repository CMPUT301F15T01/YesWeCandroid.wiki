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
2. Borrower is shown screen of all items in friends' inventories

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower
(2.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.01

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
2. Borrower is shown screen of all items in friends' inventories
3. Borrower selects category from menu
4. Borrower is shown screen of all items in friends' inventories that are in the specified category

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower
(2.1) Message is show to inform the user that no items matched their criteria
(4) No friends have any items in their inventory that are in the specified category and are viewable by the borrower
(4.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.02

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
2. Borrower is shown screen of all items in friends' inventories
3. Borrower enters textual query into search bar
4. Borrower is shown screen of all items in friends' inventories that match any part of the textual query

###### Exceptions
(2) No friends have any items in their inventory that are viewable by the borrower
(2.1) Message is show to inform the user that no items matched their criteria
(4) No friends have any items in their inventory that match any part of the textual query and are viewable by the borrower
(4.1) Message is show to inform the user that no items matched their criteria

###### Related Artifacts
US03.01.03

***

## Case: Shared Items Are Searchable by Friends

###### Name
SharedItemsAreSearchableByFriends

###### Participating Actors
Owner, Friend

###### Goal

###### Trigger

###### Precondition

###### Postcondition

###### Basic Flow

###### Exceptions

###### Related Artifacts
US03.02.01