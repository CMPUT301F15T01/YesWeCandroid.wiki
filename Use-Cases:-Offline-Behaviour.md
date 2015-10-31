## Case: Add Inventory Offline

###### Name
AddInventoryOffline

###### Participating Actors
Owner

###### Goal
Make an item profile and add to inventory while offline. Automatic updates when online.

###### Trigger
Owner may be in an area where people are not connected to the web.

###### Precondition
Owner owns item. Owner registered and logged in before web outage. Owner has navigated to their inventory page.

###### Postcondition
Owner is able to save new Item profile locally, data is stored locally, and data is integrated once their device is back online.

###### Basic Flow
1. Owner selects option to add new item .
2. App displays form page to add new item (same as offline ?)
3. Owner fills the form and selects button to save
4. App displays dialog: ‘No connection, data will be displayed publically when back online’
5. Owner confirms/accepts seeing this dialog.
6. ...time passes…
7. App pushes the stored data online, seamlessly, when connection is found

###### Exceptions

###### Qualities

###### Constraints
The user is unable to change their email.

###### Related Artifacts
US09.01.01, [Test case "testAddInventoryOffline"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)

***

## Case: Make Trade Offline

###### Name
MakeTradeOffline

###### Participating Actors
Borrower

###### Goal
Complete a trade while offline.

###### Trigger
Owner may be in an area where people are not connected to the web.

###### Precondition
Owner owns item. Owner registered and logged in before web outage.

###### Postcondition
Owner is able to save new Item profile locally, and data is integrated once their device is back online.

###### Basic Flow
1. Owner selects option to add new item
2. App displays form page to add new item
3. Owner fills the form and selects button to save
4. App notifies Owner: ‘No connection, offer will be sent to owner when connection returns’
5. Owner confirms/accepts seeing this dialog
6. ...time passes...
7. App pushes the stored data online, seamlessly, when connection is found

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US09.02.01, [Test case "testMakeTradeOffline"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)

***

## Case: View Previously Viewed Inventories

###### Name
ViewPreviouslyViewedInventories

###### Participating Actors
Borrower

###### Goal
Borrower should have access to their ‘browsing history’.

###### Trigger
Borrower saw something they liked before, and wants to go back to it.

###### Precondition
Borrower has previously browsed this inventory before and the inventory belongs to their friend.

###### Postcondition
Borrower is browsing their previously viewed inventory.

###### Basic Flow
1. Borrower selects tab for previously viewed inventories (and/or saved inventories)
2. App opens them up
3. Borrower browses

###### Alternate Flow
1. User browses an inventory and selects it to be saved
2. App saves the inventory to user’s personal inventory collection and nottifies user: ‘Inventory has been saved’

###### Exceptions

###### Qualities

###### Constraints

###### Related Artifacts
US09.03.01, [Test case "testViewPreviouslyViewedInventories"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)
