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
|Scans the QR code and redirects to event page|QREventLinker|

### QRGenerator
| Responsibility| Collab|
|------------|----------|
|Generates a QR code| QREventLinker|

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

# Views

### SignupActivity
| Responsibility| Collab|
|------------|----------|
|Displays the signup form| SignUpValidator |
|Takes in user information| AdminLoginActivity |
|Sends data for profile validation and creation||
|Has a button that takes you to admin login page||

### EventBlobActivity
| Responsibility| Collab|
|------------|----------|
|Minimal view of the event|EventUserLink|
|Shows user status with the event|EventActivityController|
|Shows more event details when clicked||

### HomeActivity
| Responsibility| Collab|
|------------|----------|
|Shows confirmed, pending, past events|EventBlobActivity|
|Shows events that needs user attention|EventDB|
||UserProfile|

### SearchActivity
| Responsibility| Collab|
|------------|----------|
|Enables user to browse through events|EventBlobActivity|
|Contains button to scan QR code|EventDB|
|Has filtering and sorting event/profile functionalities|UserProfile|
|Enables admin to browse through events, profiles, organizers|ProfileDB|
|Contains a button that shows info about the lottery system||

### NotificationsActivity
| Responsibility| Collab|
|------------|----------|
|Shows all notifications received by user|UserProfile|
|Provides easy access by clicking on notification to the event page||

### ProfileActivity
| Responsibility| Collab|
|------------|----------|
|Shows the profile details of the user|UserProfile|
|Shows current preferences of the user and ability to change preferences|ProfileEditActivity|

### QRActivity
| Responsibility| Collab|
|------------|----------|
|View of the QR Scanner that will scan the QR code||

### EventInitialActivity
| Responsibility| Collab|
|------------|----------|
|Shows the event page when user is not in the waitlist|Event|
|Enables user to join an event| EventActionHandler|

### EventWaitListActivity
| Responsibility| Collab|
|------------|----------|
|Shows event page when user in waitlist|Event|
|Enables user to leave an event|EventUserLink|
||EventActionHandler|

### EventSampledActivity
| Responsibility| Collab|
|------------|----------|
|Event view when user won the lottery|Event|
|Enables user to accept/decline if they've won the event lottery|EventUserLink|
||EventActionHandler|

### CreateEventAcitivity
| Responsibility| Collab|
|------------|----------|
|Takes in details of the event from organizer|Event|
|Organizer can preview the event and create it|EventInitialActivity|
|Organizer can add a poster for the event|CreateEventHandler|
||EditPosterHandler|

### OrganizerEventActivity
| Responsibility| Collab|
|------------|----------|
|Shows event page from the POV of organizer|Event|
|Allows organizer to edit poster|UserProfile|
|Shows number of and details of entrants in waitlist|EventActionHandler|
|Allows organizer to sample lottery winners from waitlist|GeolocationActivity|
|After sampling, allows organizer to remove someone from sampled list||
|After sampling, allows organizer to fill spots if anyone declines lottery||
|Has a button that takes you to the geolocation page||
|Has a button that shows QR code that organizer can share||

### EntrantListActivity
| Responsibility| Collab|
|------------|----------|
|Shows all event participants|Event|
|Allows organizer to export participant list to a CSV file|ProfileDB|
||UserProfile|

### GeolocationActivity
| Responsibility| Collab|
|------------|----------|
|Shows map of participants of the event|Event|
||ProfileDB|
||UserProfile|

### AdminLoginActivity
| Responsibility| Collab|
|------------|----------|
|Login screen for admin|LoginVerifier|
|Takes in username and password|AdminHomeActivity|
|Goes to admin home page if successfully logged in||

### AdminHomeActivity
| Responsibility| Collab|
|------------|----------|
|Shows statistics of app users and events|ProfileDB|
||EventDB|

### ManageProfileActivity
| Responsibility| Collab|
|------------|----------|
|Screen where admin can view a profile and delete it|UserProfile|
||ManageProfileHandler |

### ManageOrganizerActivity
| Responsibility| Collab|
|------------|----------|
|Screen where admin can view the profile of an organizer and delete it|UserProfile|
||ManageOrganizerHandler|

### ManagePictureActivity
| Responsibility| Collab|
|------------|----------|
|Screen where admin can browse through uploaded posters and remove them|PicturesDB|

### AdminEventActivity
| Responsibility| Collab|
|------------|----------|
|Shows event screen from POV of Admin|Event|
|Has a button where admin can remove uploaded poster||
|Enables admin to delete the event||

# Controllers

### LoginVerifier
| Responsibility| Collab|
|------------|----------|
|Verifies if the (admin) user has entered the correct credentials |ProfileDB|
|Show the AdminHomeActivity if successfully logged in |AdminHomeActivity|

### SignUpValidator
| Responsibility| Collab|
|------------|----------|
|Verifies if the entered details are of the correct format| ManageProfileHandler |
|Adds user details to ProfileDB if successfully signed up | DeviceAuthenticator |

### DeviceAuthenticator
| Responsibility| Collab|
|------------|----------|
|Logs user in if current device is registered |ProfileDB|
|Adds new device if a user successfully signs up| ManageProfileHandler |
|Deletes device if account is deleted| HomeActivity|

### ProfileEditActivity
| Responsibility| Collab|
|------------|----------|
|Modifies user details if modified| ProfileDB|

### QREventLinker
| Responsibility| Collab|
|------------|----------|
|Links a QR code to an Event| QRDB|
|Adds a new QR code when generated||

### EventActionHandler
| Responsibility| Collab|
|------------|----------|
|Create EventUserLink and update Event userCollection and UserProfile eventCollection when join (waitlist) button is clicked| UserProfile |
|Delete EventUserLink from Event userCollection and UserProfile eventCollection when leave (waitlist) button is clicked| Event|
|Change status according to button pressed (accept/decline) in Event userCollection and UserProfile eventCollection||
|Change status to cancelled in Event userCollection and UserProfile eventCollection if organizer cancels user||

### EventActivityController
| Responsibility| Collab|
|------------|----------|
|Checks status and decides which view is shown|UserProfile|
||EventInitialActivity|
||EventWaitListActivity|
||EventSampledActivity|

### CreateEventHandler
| Responsibility| Collab|
|------------|----------|
| Handles the creation of events| EventDB|

### EditPosterHandler
| Responsibility| Collab|
|------------|----------|
|Adds a new poster for an event | PicturesDB|
|Modifies current poster of an event if changed||
|Deletes old poster if a new poster is set||

### ManageProfileHandler 
| Responsibility| Collab|
|------------|----------|
|Adds a new UserProfile if successfully signed up| ProfileDB|
|Deletes a UserProfile if account is deleted| EventDB|
|Deletes all events associated with that user||

### ManageOrganizerHandler
| Responsibility| Collab|
|------------|----------|
|Deletes organizers UserProfile if account is deleted| ProfileDB|
|Deletes all events associated with that organizer| EventDB|

### ManageEventHandler
| Responsibility| Collab|
|------------|----------|
|Deletes all EventUserLinks associated with that Event if deleted |EventDB|
||ProfileDB|

### ManageImageHandler
| Responsibility| Collab|
|------------|----------|
|Deletes the picture if deleted| PicturesDB|