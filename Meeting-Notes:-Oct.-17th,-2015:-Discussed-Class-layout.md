## No absences

### Inventory 

(implements Collection)


***


###Trinket 
* accessibility: String 
* name:String
* quantity:Integer
* quality:String
* description:String
* category:String
* photos ArrayList</Photo>/ 


***

### Trade
* sender:TradeManager
* receiver: TradeManager
* offeredItems: Inventory 
* requestedItems: Inventory
* active: Bool 

setAcceptDetails(String)

isClosed():Bool

wasAccepted():Bool

setNumberOfItems(int)

getDataBaseOfTrades() (?)


***

###SearchItems
* Category
* Query

search(User) (Constructor)

search(Collection<User>)  (Another Constructor) 

getAllItems():Inventory 

***


### ContactInfo
* contact:String 
* address: String
* phoneNumber: String 
* postalCode: String 

***

### UserProfile
* name: String
* city: String 
* ContactInfo: contactInfo

***


### FriendsList 
(implements List, contains Friend obhjects) 


***

###Friend 
*User user
*Boolean isTracked


***

###Trade Manager
* ArrayList<Notification> notifications
* archiver: TradeArchiver

proposeTrade(Trade)

proposeCounterTrade(Trade) 

acceptTrade(Trade)

declineTrade(Trade)

deleteTrade(Trade)
 


***

###NotificationManager
(in charge of in-app notifications and emails) 
***
### User
* profile:UserProfile
* friendsList: FriendsList
* trackedFriends: TrackedFriendsList
* inventory: Inventory
* tradeManager: TradeManager
* notificationManager: NotificationManager
* usrSettings: UserSettings

***

###UserSettings 
* are PhotosDownloadable: Bool 

***

###CommunicationsManager 
(the border between you and the internet - a singleton class) 

(the data will be pushed to the database)

pushUpdate()







