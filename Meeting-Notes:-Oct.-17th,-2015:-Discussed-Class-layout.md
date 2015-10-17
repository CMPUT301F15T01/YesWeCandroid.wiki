## Notes:
On UI Mockup, change Trade to Friends on HOmePage

## No absences

### Inventory  
##### Container

(implements Collection)


***


###Trinket  
##### Container
* accessibility: String 
* name:String
* quantity:Integer
* quality:String
* description:String
* category:String
* photos ArrayList\<Photo\> 


***

### Trade 
##### Container 
* sender:TradeManager
* receiver: TradeManager
* offeredItems: Inventory 
* requestedItems: Inventory
* status: String

***

###Searcher  
##### Actor
//single

searchUserInventoryByCategory(User user, String category)

searchUserInventoryByDescription(User user, String description)

//multiple

searchMultipleUserInventoriesByCategory(List\<User\> users, String category)

searchMultipleUserInventoriesByDescription(List\<User\> users, String description)
***


### ContactInfo
##### Container
* contact:String 
* address: String
* phoneNumber: String 
* postalCode: String 

***

### UserProfile
#####Container
* name: String
* city: String 
* ContactInfo: contactInfo

***


### FriendsList 
#####Container 
(implements Collection, contains Friend objects) 


***

###Friend 
#####Container
*user: User
*isTracked: Boolean


***
###TradeArchiver
#####Actor
*currentTrades: ArrayList\<Trade\>
*pastTrades: ArrayList\<Trade\>
***

###TradeManager
* notificationManager: NotificationManager
* archiver: TradeArchiver

proposeTrade(Trade)

proposeCounterTrade(Trade t, Trade counter) 

acceptTrade(Trade, String comments)

declineTrade(Trade)

deleteTrade(Trade)
 


***

###NotificationManager
(in charge of in-app notifications and emails) 


***
### User
#####Container
* profile:UserProfile
* friendsList: FriendsList
* trackedFriends: TrackedFriendsList
* inventory: Inventory
* tradeManager: TradeManager
* notificationManager: NotificationManager
* userSettings: UserSettings

***

###UserSettings 
* are PhotosDownloadable: Bool 

***

###CommunicationsManager 
(the border between you and the internet - a singleton class) 

(the data will be pushed to the database)

***

###UserCommunicationsManager 
(extends CommunicationsManager)

***

###TradeCommunicationsManager
 (extends CommunicationsManager)

***

###TrackedFriendsList

(extends friendsList) 





