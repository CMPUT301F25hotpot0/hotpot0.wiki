# Models

###
| Responsibility| Collab|
|------------|----------|
|||
|||
|||
|||
|||


### UserProfile
| Responsibility| Collab|
|------------|----------|
|Stores username and profile details|EventUserLink|
|Stores a collection of events the user is affiliated with|ProfileDB|
|Contains user preferences (Notification prefs)||
|Stores geolocation of user||

### Event
| Responsibility| Collab|
|------------|----------|
|Stores information about event like date, description, etc...|EventDB|
|Stores Event ID, Organizer ID|EventUserLink|
|Stores a collection of the users the event is affiliated with|QRDB|

### EventUserLink
| Responsibility| Collab|
|------------|----------|
|Links a User to an Event and has a unique ID|UserProfile|
|Stores participant status to the event|Event|
|Tracks the notifications tied to this event-user link|NotificationsDB|
||EventDB|

### QRScanner
| Responsibility| Collab|
|------------|----------|
|Scans the QR code and redirects to event page|QRDB|

### QRGenerator
| Responsibility| Collab|
|------------|----------|
|Generates a QR code||

### AdminProfile
| Responsibility| Collab|
|------------|----------|
|Stores admin username and password||
|Gives admin special admin version of the app||

### ProfileDB
| Responsibility| Collab|
|------------|----------|
|Collection of all user profiles|UserProfile|
|Collection of admin profiles|AdminProfile|


### PicturesDB
| Responsibility| Collab|
|------------|----------|
|Stores all event posters uploaded by organizers||

### EventDB
| Responsibility| Collab|
|------------|----------|
|Stores all events|Event|

### QRDB
| Responsibility| Collab|
|------------|----------|
|Stores connected QR code and event|Event|

### NotificationsDB
| Responsibility| Collab|
|------------|----------|
|Stores all notifications text and the event it is linked to|EventUserLink|

