## Case: Add Item

###### Name
AddItemToInventory

###### Participating Actors
Owner

###### Goal
Add an item they own to their inventory on the app

###### Trigger
Owner wants to add an item they own to their inventory

###### Precondition
Owner has a profile and is logged in, owner has an item to add to their inventory

###### Postcondition
Dialog appears saying item has been successfully added.  Item now has a profile on the app.

###### Basic Flow
1. Owner is in their inventory and clicks the Add Item button from the settings menu
2. Enter the item's details (name, quantity, brief description, quality rating, category, if it is to be shared)
3. Optionally: upload a picture of the item
4. Owner clicks the Confirm button
5. Dialog appears saying that item has been successfully added
6. Accept dialog saying item has been successfully added

###### Exceptions
(2) Owner does not fill in required details.

(2.1) Dialog will display an error message, prompting owner to fill out information properly.

(2.2) Owner is returned to add item screen to fill out required fields.

(3) Owner gives an invalid date range.

(3.1) Dialog will display an error message, prompting owner to correct dates.

(3.2) Owner is returned to add item screen to re-enter dates or change availability to open.

###### Related Artifacts
US01.01.01, [Test case "testAddItem"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Remove Item

###### Name
RemoveItemRemoveInventory

###### Participating Actors
Owner

###### Goal
Remove an item from their inventory on the app

###### Trigger
Owner has an item in their inventory they want to remove

###### Precondition
Owner has a profile and is logged in, owner owns item

###### Postcondition
Dialog appears saying item has been successfully removed.  Item's profile is no longer on the app.

###### Basic Flow
1. Owner is in their Inventory and clicks Remove Items from the settings menu
2. Select item to remove from the inventory using a checkbox next to the item name
3. If there is more than one of that item, owner selects quantity to remove
4. Owner presses clicks the Remove button
5. Dialog appears prompting owner to confirm removal
6. Owner clicks Confirm

###### Exceptions
(1) Owner has no items in their inventory

(1.1) A dialog appears notifying the owner that they have no items in their inventory to delete

(1.2) After accepting the dialog, the user is directed to their (empty) inventory page

(2) Item is currently active in a trade

(2.1) Dialog appears notifying owner that item is active in a trade and that the trade must be resolved prior to deletion.

(2.2) Owner is directed to their trades page.

(6) Owner presses cancel

(6.1) Owner is directed to their inventory page.  The item is not removed.

###### Related Artifacts
US01.01.01, US01.05.01, [Test case "testRemoveItem"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: View Inventory

###### Name:
ViewMyInventory

###### Participating Actors
Owner

###### Goal
View the items in their inventory

###### Trigger
Owner wants to see the items they currently have in their inventory

###### Precondition
Owner has a profile and is logged in

###### Postcondition
App displays the items in the user's inventory

###### Basic Flow
1. User selects Inventory
2. App displays all items in the user's inventory on the screen
3. If there are many items in the inventory, the user may have to scroll down the page to view them all

###### Related Artifacts
US01.012.01, [Test case "testHasInventory"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: View Inventory Details

###### Name:
ViewMyInventoryDetails

###### Participating Actors
Owner

###### Goal
View details about the owner's inventory

###### Trigger
Owner wants to view details about their inventory as a whole

###### Precondition
Owner has a profile and is logged in

###### Postcondition
App displays details about the owner's inventory

###### Basic Flow
1. User selects Inventory then selects Details
2. App displays a screen with details about the inventory as a whole (such as number of items)

###### Related Artifacts
US01.02.01, [Test cases "testNumberOfItemsInInventory", "testIsInventoryEmpty"] (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: View Inventory Item

###### Name:
ViewItemFromInventory

###### Participating Actors
Owner

###### Goal
View the profile of an item in their inventory

###### Trigger
Owner wants view an item in their inventory

###### Precondition
Owner has a profile and is logged in, there is an item in the user's inventory

###### Postcondition
App displays the profile of an item in the user's inventory

###### Basic Flow
1. User selects an item from their inventory
2. App displays all information the owner has entered about the item, including any photos the owner has uploaded

###### Related Artifacts
US01.03.01, [Test case "testHasItem"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Change Share Settings of Item

###### Name:
ChangeShareSettingsOfItemInInventory

###### Participating Actors
Owner

###### Goal
Change the share settings of an item

###### Trigger
Owner wants change the share settings of an item from public to private (or vice versa)

###### Precondition
Owner has a profile and is logged in, there is an item in the user's inventory

###### Postcondition
Item's share status is changed.  It's visibility to other users is modified accordingly.

###### Basic Flow
1. User selects an item from their inventory
2. App displays all information the owner has entered about the item, including it's current share status
3. User selects Edit Item option
4. App displays item's information in an editable format
5. User changes the Share attribute to the desired value and confirms the edits
6. A dialog appears notifying the user that item's details were successfully updated
7. The user dismisses the dialog
8. The app returns to the static profile of the item, now showing its new share status

###### Related Artifacts
US01.03.01, [Test case "testShareSettings"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Edit Item in Inventory

###### Name:
EditItemFromInventory

###### Participating Actors
Owner

###### Goal
Edit an item in the inventory and its attributes

###### Trigger
Owner wants modify an item they have added to their inventory

###### Precondition
Owner has a profile and is logged in, there is an item in the user's inventory

###### Postcondition
Item and its profile are updated on the app

###### Basic Flow
1. User selects an item from their inventory
2. App displays all information the owner has entered about the item
3. User selects Edit Item option
4. App displays item's information in an editable format
5. User changes any information about the item they want and clicks Confirm button
6. A dialog appears notifying the user that item's details were successfully updated
7. The user dismisses the dialog
8. The app returns to the static profile of the item, now showing its new information

###### Exceptions
(1) Owner has no items in their inventory - same as use case RemoveItemFromInventory

(5) Owner enters invalid values - same as use case AddItemToInventory

###### Related Artifacts
US01.04.01, US01.01.01, [Test case "testShareSettings", "testChangeItemName", "testChangeItemQuantity", "testChangeItemquality", "testChangeItemDescription", "testChangeItemCategory"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Batch Delete Items From Inventory

###### Name:
BatchDeleteItemsInInventory

###### Participating Actors
Owner

###### Goal
Delete one or more items from the user's inventory

###### Trigger
Owner wants to quickly remove some items from their inventory

###### Precondition
Owner has a profile and is logged in, there is at least one item in the user's inventory

###### Postcondition
Item(s) are removed from the user's inventory

###### Basic Flow
1. User views their inventory and selects Remove Items from the settings menu
2. User selects the item(s) they wish to delete using checkboxes next to each item
3. A dialog appears asking the user to confirm the deletion
4. The user accepts the dialog
5. A dialog appears notifying the user the deletion was successful
6. The user dismisses the dialog
7. The app displays the user's inventory, the removed items are no longer there

###### Exceptions
(1) Owner has no items in their inventory - same as use case RemoveItemFromInventory

(2) If an item has a quantity greater than 1, all items that type are removed.  The user is not prompted to choose how many should be removed.

###### Related Artifacts
US01.05.01, [Test case "testBatchItemRemoval"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Change Category of Item

###### Name:
ChangeCategoryOfItemInInventory

###### Participating Actors
Owner

###### Goal
Change the category of an item

###### Trigger
Owner wants change the category of an item to a more accurate one

###### Precondition
Owner has a profile and is logged in, there is an item in the user's inventory

###### Postcondition
Item's category is changed.  Filtering based on that category now includes the item in the results.

###### Basic Flow
1. User selects an item from their inventory
2. App displays all information the owner has entered about the item, including it's current category
3. User selects Edit Item option
4. App displays item's information in an editable format
5. User changes the Category attribute to the desired value from a list of 10 possible categories and confirms the edits
6. A dialog appears notifying the user that item's details were successfully updated
7. The user dismisses the dialog
8. The app returns to the static profile of the item, now showing its new category

###### Related Artifacts
US01.06.01, US01.04.01, [Test case "testChangeItemCategory"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)

***

## Case: Quickly Add Item

###### Name
QuickAddItemWorkflow

###### Participating Actors
Owner

###### Goal
Adding an item to the owner's inventory should have minimal steps

###### Trigger
Owner wants to add an item they own to their inventory

###### Precondition
Owner has a profile and is logged in, owner has an item to add to their inventory

###### Postcondition
Dialog appears saying item has been successfully added.  Item now has a profile on the app.

###### Basic Flow
1. From the home page, owner clicks the Inventory button
2. App displays the owner's inventory
3. On the inventory screen, owner clicks the Add Item button from the settings menu
4. Application shows screen prompting user to add required information for item.  Each detail has its own input field.
    (4.1) Name and brief description must be input as text

    (4.2) Quantity has a default value of 1, which can be changed

    (4.3) Category and quality rating are selected from drop-down lists

    (4.4) Shared is a yes/no value, with its default being yes (shared)
    
    (4.5) Availability's default is open, which can be changed to a date range
5. User fills in fields and changes any default values to match the item
6. Optionally: upload a picture of the item
7. User confirms details
8. Dialog appears saying that item has been successfully added
9. User accepts dialog saying item has been successfully added

###### Exceptions
(5) Owner does not fill in required details.

(5.1) Dialog will display an error message, prompting owner to fill out information properly.

(5.2) Owner is returned to add item screen to fill out required fields.

###### Related Artifacts
US01.07.01, US01.01.01, [Test case "testAddItem"](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/InventoryTests.java)
