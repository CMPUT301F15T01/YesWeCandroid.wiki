## Inventory - US01.01.01
### Name:
AddItemToInventory
### Participating Actors
Owner
### Goal
Add an item they own to their inventory on the app
### Trigger
Owner presses options button -> Owner presses add item
### Precondition
Owner has a profile and is logged in, owner owns item
### Postconditon
Dialog appears saying item has been successfully added.  Item now has a profile on the app.
### Basic Flow
1. Owner goes to Options->Add Item
2. Enter the item's details (name, quantity, brief description, quality rating)
3. Specify item's availability as either open or have them enter a start and end date 
4. Optionally: upload a picture of the item
5. Click Add
6. Dialog appears saying that item has been successfully added
7. Accept dialog saying item has been successfully added
Exception:
(2) Owner does not fill in required details.  
(2.1) Dialog will display an error message, prompting owner to fill out information properly.
(2.2) Owner is returned to add item screen to fill out required fields.
(3) Owner gives an invalid date range.
(3.1) Dialog will display an error message, prompting owner to correct dates.
(3.2) Owner is returned to add item screen to re-enter dates or change availability to open.

