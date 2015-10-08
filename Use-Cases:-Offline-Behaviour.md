####Name:  
AddInventoryOffline
####Actors: 
Owner
####Goals: 
Make an item profile and add to inventory while offline. Automatic updates when online
####Trigger: 
Owner may be in an area where people are not connected to the web 
####PreCondition: 
Owner owns item. Owner registered and logged in before web outage. 
####PostCondition: 
Owner is able to save new Item profile locally, and data is integrated once their device is back online. 
####Basic Flow: 
1. Owner selects option to add new item .
1. App displays form page to add new item (same as offline ?)
1. Owner fills the form and selects button to save
1. App displays dialog: ‘No connection, data will be displayed publically when back online’
1. Owner confirms/accepts seeing this dialog. 
1. ...time passes… 
1. App pushes the stored data online, seamlessly 

####Exceptions:

####Qualities: 

####Constraints:  
The user is unable to change their email (we talked about this on slack) 

####Related Artifacts: 
US09.01.01
       
***
####Name:  
MakeTradeOffline 
####Actors: 
Borrower
####Goals: 
Complete a trade while offline? 
####Trigger: 
Owner may be in an area where people are not connected to the web 
####PreCondition: 
Owner owns item. Owner registered and logged in before web outage. 
####PostCondition: 
Owner is able to save new Item profile locally, and data is integrated once their device is back online. 
####Basic Flow: 
1. Owner selects option to add new item .
1. App displays form page to add new item (same as offline ?)
1. Owner fills the form and selects button to save
1. App displays dialog: ‘No connection, data will be displayed publically when back online’
1. Owner confirms/accepts seeing this dialog. 

####Exceptions:

####Qualities: 

####Constraints:  

####Related Artifacts: 

***
####Name:  
ViewPreviouslyViewedInventories 
####Actors: 
Borrower
####Goals: 
Borrower should have access to their ‘browsing history’ 
####Trigger: 
Borrower saw something they liked before, and wants to go back to it.  
####PreCondition: 
Borrower has previously browsed this inventory before and the inventory belongs to their friend  
####PostCondition: 
Borrower is browsing their previously viewed inventory
####Basic Flow:
Borrower selects tab for previously viewed inventories (and/or saved inventories)  
App opens them up
Borrower browses
Alternate Flow: 
User browses an inventory and selects it to be saved
App saves the inventory to user’s personal inventory collection and nottifies user: ‘Inventory has been saved’

####Exceptions:

####Qualities: 

####Constraints:  
Related Artifacts: 