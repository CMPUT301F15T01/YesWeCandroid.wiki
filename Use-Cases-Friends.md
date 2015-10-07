# Friends
## US02.01.01
### Name
TrackFriends
### Participating Actors
Owner
### Goal
Track people that the owner knows by adding a textual user name.
### Trigger
Owner goes to their profile and selects the "friends" button.
### Precondition
Owner has a profile and is logged in, and is friends with the friend they would like to track.
### Postcondition
Dialog appears saying friend has been successfully added to be tracked.  Friend is now listed under "friends" and can be tracked.
### Basic Flow
1. Owner goes to Profile->Friends-> track friend
2. Enter the textual user name of the friend that the owner would like to track.
3. Click "track friend".
4. Dialog appears saying that the friend has successfully been tracked.
5. Accept dialog saying friend has been successfully tracked.
Exception:
(2) That user name entered has a typo.
(2.1) Dialog will display an error message, prompting owner to check for typo.
(2.2) Owner is returned to re enter user name, or directed to screen to add a new friend.

## US02.02.01
### Name:
AddFriend
### Participating Actors
Owner
### Goal
Add a friend to friends list.
### Trigger
Owner goes to profile and selects "add friend".
### Precondition
Owner has a profile and is logged in.
### Postcondition
Dialog appears saying friend has been successfully added.  
### Basic Flow
1. Owner goes to profile -> friends -> add friend.
2. Enter the user name of the friend that you would like to add.
3. Owner presses "Find Friend".
4. Dialog appears prompting owner to confirm to add the entered username as a friend.
6. Owner selects "Confirm".
7. Dialog appears notifying owner that friend has been added.
Exception:
(2) Username entered is not valid.
(2.1) Dialog appears notifying owner that the entered username was not valid.
(2.2) Owner is directed back to the Add Friend page.
(6) Owner presses cancel
(6.1) Owner is directed to their Add Friend page, friend is not added.

## US02.03.01
### Name:
RemoveFriend
### Participating Actors
Owner
### Goal
Remove a friend from the friends list.
### Trigger
Owner goes to profile and selects "remove friend".
### Precondition
Owner has a profile and is logged in.
### Postcondition
Dialog appears saying friend has been successfully removed.  
### Basic Flow
1. Owner goes to profile -> friends -> remove friend.
2. Enter the user name of the friend that you would like to remove.
3. Owner presses "Remove Friend".
4. Dialog appears prompting owner to confirm to remove the friend with the entered username.
6. Owner selects "Confirm".
7. Dialog appears notifying owner that friend has been removed.
Exception:
(2) Username entered is not valid.
(2.1) Dialog appears notifying owner that the entered username was not valid.
(2.2) Owner is directed back to the Remove Friend page.
(6) Owner presses cancel
(6.1) Owner is directed to their Remove Friend page, friend is not removed.

## US02.04.01
### Name:
ProfileInformation
### Participating Actors
Owner
### Goal

### Trigger

### Precondition
Owner has a profile and is logged in.
### Postcondition
 
### Basic Flow

Exception:

## US02.05.01
### Name:
PublicityOfInformation
### Participating Actors
Owner
### Goal

### Trigger

### Precondition
Owner has a profile and is logged in.
### Postcondition
 
### Basic Flow

Exception: