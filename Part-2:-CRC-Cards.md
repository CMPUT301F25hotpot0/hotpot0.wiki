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
|Stores a collection of events the user is affiliated with||
|Contains user preferences (Notification prefs)||
|Stores geolocation of user||

### Event
| Responsibility| Collab|
|------------|----------|
|Stores information about event like date, description, etc...||
|Stores Event ID, Organizer ID||
|Stores a collection of the users the event is affiliated with||

### EventUserLink
| Responsibility| Collab|
|------------|----------|
|Links a User to an Event and has a unique ID|UserProfile|
|Stores participant status to the event|Event|
|Tracks the notifications tied to this event-user link|NotificationsDB|


