####Name:  
AddInventoryOffline
####Actors: 
Owner
####Goals: 
Make an item profile and add to inventory while offline. Automatic updates when online
####Trigger: 
Owner may be in an area where people are not connected to the web 
####PreCondition: 
Owner owns item. Owner registered and logged in before web outage. Owner has navigated to their inventory page.  
####PostCondition: 
Owner is able to save new Item profile locally, data is stored locally, and data is integrated once their device is back online. 
####Basic Flow: 
1. Owner selects option to add new item .
1. App displays form page to add new item (same as offline ?)
1. Owner fills the form and selects button to save
1. App displays dialog: ‘No connection, data will be displayed publically when back online’
1. Owner confirms/accepts seeing this dialog. 
1. ...time passes… 
1. App pushes the stored data online, seamlessly, when connection is found

####Exceptions:

####Qualities: 

####Constraints:  
The user is unable to change their email (we talked about this on slack) 

####Related Artifacts: 
US09.01.01
[Test Case: OfflineBehaviourTests.testAddInventoryOffline()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)
       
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
1. App notifies Owner: ‘No connection, offer will be sent to owner when connection returns’
1. Owner confirms/accepts seeing this dialog. 
1. ...time passes… 
1. App pushes the stored data online, seamlessly, when connection is found


####Exceptions:

####Qualities: 

####Constraints:  

####Related Artifacts: 
US09.02.01
[Test Case: OfflineBehaviourTests.testAddTradeOffline()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)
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
1. Borrower selects tab for previously viewed inventories (and/or saved inventories)  
1. App opens them up
1. Borrower browses

####Alternate Flow: 
1. User browses an inventory and selects it to be saved
1. App saves the inventory to user’s personal inventory collection and nottifies user: ‘Inventory has been saved’

####Exceptions:

####Qualities: 

####Constraints:  
Related Artifacts: 
US09.03.01
[Test Case: OfflineBehaviourTests.testViewPreviouslyViewedInventories()](https://github.com/CMPUT301F15T01/YesWeCandroid/blob/53b71f48949e8dfcb2b4ca27010a37c79e278543/app/src/androidTest/java/ca/ualberta/trinkettrader/OfflineBehaviourTests.java)