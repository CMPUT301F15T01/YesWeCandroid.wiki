# Trade with Friends
## Case: Offer a trade
### Name
SuggestTrade
### Participating Actors
Owner, Borrower
### Goal
The "hopeful" borrower proposes a trade with the owner of a item.
### Trigger
Borrower finds an item of jewelry that they would like to borrow.  
### Precondition
Owner has a profile and is logged in.  
### Postcondition
Dialog appears saying that trade has officially been requested.  
### Basic Flow  
1. Borrower finds an item they would like in a friends inventory.    
2. Borrower chooses to propose a trade.   
3. System directs the borrower to the trade screen.  
4. Borrower fills in the field for who the trade is with, what item and quantity of the item they would like to obtain, and what they are offering in return.   
5. Borrower chooses to set up trade. 
6. System requests borrower to confirm that the fields were filled out correctly.  
7. Borrower confirms information.   
8. System saves information and sends the trade request and information to the Owner of the item(s).
9. Borrower is given the choice to propose another trade or return to their profile.  
10. System responds accordingly.   
Exception:  
(4) Borrower incorrectly fills out fields and item, or quantity of item, do not exist.   
(4.1) System informs the borrower that their request is invalid, and the borrower is returned to correct the information.   
(4.2) Owner corrects information and resubmits.  
(4.3) Owner enters back into the basic flow. 
   
### Related Artifacts
US04.01.01, Test Case "testProposedTrade"  
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Edit a proposed trade
### Name
EditTrade
### Participating Actors
Owner, Borrower
### Goal
To edit the information in the suggested trade or counter trade.
### Trigger
Borrower or owner decides they want to change what is in the current proposal.  
### Precondition  
Owner/Borrower has a profile, is currently logged in, and is currently in a trade negotiation.  
### Postcondition
Dialog appears saying that trade has successfully been edited, and system notifies the involved parties.  
### Basic Flow  
1. Owner or borrower goes to trade/counter trade and chooses to edit the trade.    
2. System brings up the current information in editable fields.    
3. Owner/borrower edits the fields, and indicates that they are finished editing.    
4. System requests owner/borrower to confirm the information.    
5. Owner/borrower confirms information.  
6. System saves information and notifies the involved parties of the changes.  
7. Owner/borrower is directed back to their profile.      
Exception:  
(4) Owner/borrower chooses to cancel the editing.     
(4.1) System returns owner/borrower back to their profile, does not save any edits made to the trade.   

### Related Artifacts
US04.05.01, test case "testEditTrade"  
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Delete a proposed trade
### Name
DeleteTrade
### Participating Actors
Owner, Borrower
### Goal
To delete a proposed trade.  
### Trigger
Borrower or owner decides they no longer want to trade with this friend for this item.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, and is currently in a trade negotiation.  
### Postcondition
Dialog appears saying that trade has successfully been removed, and system notifies the involved parties.  
### Basic Flow  
1. Owner or borrower goes to trade/counter trade and chooses to remove the trade.    
2. System requests that the owner/borrower confirms that they would like to remove this trade.      
3. Owner/borrower confirms.     
4. System deletes trade from current trades, and notifies the involved parties.      
Exception:  
(2) Owner/borrower chooses to cancel the deletion, and keep the trade.      
(4.1) System returns owner/borrower back to their profile, does not delete the trade.    

### Related Artifacts
US04.06.01,  test case "testDeleteTrade"  
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Owner/Borrower can browse all current trades involving them.
### Name
BrowseCurrentTrade
### Participating Actors
Owner, Borrower
### Goal  
The owner/borrower can browse trades that they are currently involved in.  
### Trigger  
Owner/borrower decides they would like to see the trades that they are currently involved in.     
### Precondition  
Owner/Borrower has a profile, is currently logged in, and is currently in at least one trade negotiation.  
### Postcondition  
Owner/borrower viewed the details of at least one trade.    
### Basic Flow  
1. Owner or borrower goes to their profile and chooses trades.   
2. System directs owner/borrower to main trades section.      
3. Owner/borrower chooses to view current trades.       
4. System displays a list of the trades that the owner/borrower is currently active in.  
5. Owner/borrower can select a trade to view the specific details of that trade.  
6. System will display details of selected trade.        
Exception:  
(3) Owner/borrower does not have any current trades.       
(3.1) System returns owner/borrower back to their profile.    

### Related Artifacts
US04.08.01, test case "testCurrentTrades"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Owner/Borrower can browse all past trades involving them.
### Name
BrowsePastTrades
### Participating Actors
Owner, Borrower
### Goal  
The owner/borrower can browse trades that they have been involved in.   
### Trigger  
Owner/borrower decides they would like to see the trades that they have participated in in the past.     
### Precondition  
Owner/Borrower has a profile, is currently logged in, and has been engaged in at least one trade negotiation.  
### Postcondition  
Owner/borrower viewed the details of at least one past trade.    
### Basic Flow  
1. Owner or borrower goes to their profile and chooses trades.   
2. System directs owner/borrower to main trades section.      
3. Owner/borrower chooses to view past trades.       
4. System displays a list of the trades that the owner/borrower is currently active in.  
5. Owner/borrower can select a trade to view the specific details of that trade.  
6. System will display details of selected trade.        
Exception:  
(3) Owner/borrower does not have any past trades.       
(3.1) System returns owner/borrower back to their profile.    

### Related Artifacts
US04.08.01, test case "testPastTrades"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Owner/Borrower can browse all current trades involving them as either the borrower or owner.
### Name
BrowseCurrentTrade
### Participating Actors
Owner, Borrower
### Goal  
The owner/borrower can browse trades that they are currently involved in.  
### Trigger  
Owner/borrower decides they would like to see the trades that they are currently involved in.     
### Precondition  
Owner/Borrower has a profile, is currently logged in, and is currently in at least one trade negotiation.  
### Postcondition  
Owner/borrower viewed the details of at least one trade.    
### Basic Flow  
1. Owner or borrower goes to their profile and chooses trades.   
2. System directs owner/borrower to main trades section.      
3. Owner/borrower chooses to view current trades.       
4. System displays a list of the trades that the owner/borrower is currently active in.  
5. Owner/borrower can select a trade to view the specific details of that trade.  
6. System will display details of selected trade.        
Exception:  
(3) Owner/borrower does not have any current trades.       
(3.1) System returns owner/borrower back to their profile.    

### Related Artifacts
US04.09.01, test case "testCurrentTrades"
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  

## Case: Owner/Borrower can browse all past trades involving them as the borrower or owner.
### Name
BrowsePastTrades
### Participating Actors
Owner, Borrower
### Goal  
The owner/borrower can browse trades that they have been involved in.   
### Trigger  
Owner/borrower decides they would like to see the trades that they have participated in in the past.     
### Precondition  
Owner/Borrower has a profile, is currently logged in, and has been engaged in at least one trade negotiation.  
### Postcondition  
Owner/borrower viewed the details of at least one past trade.    
### Basic Flow  
1. Owner or borrower goes to their profile and chooses trades.   
2. System directs owner/borrower to main trades section.      
3. Owner/borrower chooses to view past trades.       
4. System displays a list of the trades that the owner/borrower is currently active in.  
5. Owner/borrower can select a trade to view the specific details of that trade.  
6. System will display details of selected trade.        
Exception:  
(3) Owner/borrower does not have any past trades.       
(3.1) System returns owner/borrower back to their profile.    

### Related Artifacts
US04.09.01, test case "testPastTrades"  
https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java  


## Case:  Be Notified of a Proposed Trade
### Name
GetNotifiedAboutProposedTrade
### Participating Actors
Owner
### Goal
Notify owner about a trade proposed by a borrower.  
### Trigger
Borrower proposes a trade, owner views their own home page.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, borrower has proposed a new trade to owner.  
### Postcondition
Owner view the proposed trade.  
### Basic Flow  
1. User views their home page
2. App displays an icon on the "Offers" button indicating they have received a new offer  
3. User selects the Offers button
4. App displays the details of the offer, including the item the borrower wants and the item[s] they have offered 

### Related Artifacts  
US04.02.01, Test case "testHasNotification" (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java)  

## Case:  Accept a Proposed Trade
### Name
AcceptAProposedTradeFromABorrower
### Participating Actors
Owner
### Goal
Owner accepts the trade proposed by a borrower.  
### Trigger
Borrower proposes a trade, owner views the trade.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, borrower has proposed a new trade to owner.  
### Postcondition
The proposed trade is accepted.  
### Basic Flow  
1. Owner views the trade proposed to them by the borrower  
2. App displays details of the offer, along with accept and decline options  
3. Owner accepts the trade  
4. Dialog prompts user to confirm accepting the trade    
5. User accepts dialog  
6. App displays the trade as closed and accepted, emails details to both owner and borrower  

### Related Artifacts  
US04.03.01, Test case "testAcceptTrade" (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java)    

## Case:  Decline a Proposed Trade
### Name
DeclineAProposedTradeFromABorrower
### Participating Actors
Owner
### Goal
Owner declines the trade proposed by a borrower.  
### Trigger
Borrower proposes a trade, owner views the trade.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, borrower has proposed a new trade to owner.  
### Postcondition
The proposed trade is declined.  
### Basic Flow  
1. Owner views the trade proposed to them by the borrower  
2. App displays details of the offer, along with accept and decline options  
3. Owner declines the trade  
4. Dialog prompts user to confirm declining the trade  
5. User accepts dialog  
6. Dialog asks user if they want to propose a counter-offer  
7. User responds to dialog  
(7.1) If user rejects offering a counter offer, app displays offer as closed and rejected  
(7.2) If user accepts proposing a counter-offer, app directs user to define the counter-trade  

### Related Artifacts  
US04.03.01, US04.04.01, Test case "testDeclineTradeNoCounter", "testDeclineTradeWithCounter" (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java)  

## Case:  Propose a Counter-Trade
### Name
ProposeACounterTrade
### Participating Actors
Owner, Borrower
### Goal
Owner offers a counter-trade to a trade proposed by the borrower. 
### Trigger
Borrower proposes a trade, owner declines the trade.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, borrower has proposed a new trade to owner, owner has rejected this trade.  
### Postcondition
The counter-offer is sent to borrower.  
### Basic Flow  
1. Owner declines the trade proposed to them by the borrower  
2. Dialog prompts user to confirm declining the trade  
3. User accepts dialog  
4. Dialog asks user if they want to propose a counter-offer  
5. User accepts proposing a counter offer
6. App displays the trade-building page with all values initialized with the details of the original offer
7. Owner edits any information about the items for trade they would like changed  
8. Owner chooses to send trade. 
9. System requests owner to confirm that the fields were filled out correctly.  
10. Owner confirms information.   
11. System saves information and sends the trade request and information to the borrower who originally proposed the trade.

### Related Artifacts  
US04.03.01, US04.04.01, US04.01.01, Test case "testDeclineTradeWithCounter" (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java)  

## Case:  Notify Parties About Accepted Trade
### Name
NotifyParticipantsOfAcceptedTrade
### Participating Actors
Owner, Borrower
### Goal
Send confirmation of and details about a trade to both owner and borrower when trade is accepted. 
### Trigger
Borrower proposes a trade, owner accepts it.    
### Precondition  
Owner/Borrower has a profile, is currently logged in, borrower has proposed a new trade to owner, owner has accepted this trade.  
### Postcondition
Email notification of accepted trade is sent to both borrower and owner.  
### Basic Flow  
1. Owner accepts the trade proposed to them by the borrower  
2. Dialog prompts user to confirm accepting the trade  
3. User accepts dialog  
4. App directs user to screen that shows details of the trade, and has a text box to add comments about how to continue with the trade  
5. User fills out details of how to continue with the trade and confirms the information  
6. System sends email with the trade information and details about how to continue with trade to both borrower and owner

### Related Artifacts  
US04.07.01, US04.03.01, Test case "testAcceptTrade" (https://github.com/CMPUT301F15T01/YesWeCandroid/blob/master/app/src/androidTest/java/ca/ualberta/trinkettrader/TradeWithFriendsTest.java) 