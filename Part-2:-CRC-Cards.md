# Models

### 
| Responsibility| Collaborator|
|------------|----------|
|||
|||
|||
|||
|||


### UserProfile
| Responsibility| Collaborator|
|------------|----------|
|Stores profile details|ProfileDB|
|Stores a collection of events the user is affiliated with|EventUserLink|
|Contains user preferences (Notification prefs)||
|Stores geolocation of user||

### Event
| Responsibility| Collaborator|
|------------|----------|
|Stores information about event like date, description, etc...|EventDB|
|Stores Event ID, Organizer ID|EventUserLink|
|Stores a collection of the users the event is affiliated with|QRDB|

### EventUserLink
| Responsibility| Collaborator|
|------------|----------|
|Links a User to an Event and has a unique ID|UserProfile|
|Stores participant status to the event|Event|
|Tracks the notifications tied to this event-user link|NotificationsDB|

### QRScanner
| Responsibility| Collaborator|
|------------|----------|
|Scans the QR code and redirects to event page|QREventLinker|

### QRGenerator
| Responsibility| Collaborator|
|------------|----------|
|Generates a QR code| QREventLinker|

### AdminProfile
| Responsibility| Collaborator|
|------------|----------|
|Stores admin username and password|ProfileDB|
|Gives admin special admin version of the app||

### ProfileDB
| Responsibility| Collaborator|
|------------|----------|
|Collection of all user profiles|UserProfile|
|Collection of admin profiles|AdminProfile|

### PicturesDB
| Responsibility| Collaborator|
|------------|----------|
|Stores all event posters uploaded by organizers||

### EventDB
| Responsibility| Collaborator|
|------------|----------|
|Stores all events|Event|

### QRDB
| Responsibility| Collaborator|
|------------|----------|
|Stores connected QR code and event|Event|

### NotificationsDB
| Responsibility| Collaborator|
|------------|----------|
|Stores all notifications text and the event it is linked to|EventUserLink|

# Views

### SignupActivity
| Responsibility| Collaborator|
|------------|----------|
|Displays the signup form| SignUpValidator |
|Takes in user information| AdminLoginActivity |
|Sends data for profile validation and creation| HomeActivity|
|Has a button that takes you to admin login page||

### EventBlobActivity
| Responsibility| Collaborator|
|------------|----------|
|Minimal view of the event|EventUserLink|
|Shows user status with the event|EventActivityController|
|Shows more event details when clicked||

### HomeActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows confirmed, pending, past events|EventBlobActivity|
|Shows events that needs user attention|UserProfile|

### SearchActivity
| Responsibility| Collaborator|
|------------|----------|
|Enables user to browse through events|EventBlobActivity|
|Contains button to scan QR code|EventDB|
|Has filtering and sorting event/profile functionalities|UserProfile|
|Enables admin to browse through events, profiles, organizers|ProfileDB|
|Contains a button that shows info about the lottery system|QRActivity|

### NotificationsActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows all notifications received by user|UserProfile|
|Provides easy access by clicking on notification to the event page| EventActivityController |

### ProfileActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows the profile details of the user|UserProfile|
|Shows current preferences of the user and ability to change preferences|ProfileEditHandler|

### QRActivity
| Responsibility| Collaborator|
|------------|----------|
|View of the QR Scanner that will scan the QR code| QRScanner|

### EventInitialActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows the event page when user is not in the waitlist|Event|
|Enables user to join an event| EventActionHandler|

### EventWaitListActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows event page when user in waitlist|Event|
|Enables user to leave an event|EventActionHandler|

### EventSampledActivity
| Responsibility| Collaborator|
|------------|----------|
|Event view when user won the lottery|Event|
|Enables user to accept/decline if they've won the event lottery|EventActionHandler|

### CreateEventActivity
| Responsibility| Collaborator|
|------------|----------|
|Takes in details of the event from organizer|CreateEventHandler|
|Organizer can preview the event and create it|EventInitialActivity|
|Organizer can add a poster for the event|EditPosterHandler|

### OrganizerEventActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows event page from the POV of organizer|Event|
|Allows organizer to edit poster| EditPosterHandler|
|Shows number of and details of entrants in waitlist|EventActionHandler|
|Allows organizer to sample lottery winners from waitlist|GeolocationActivity|
|After sampling, allows organizer to remove someone from sampled list| QRDB|
|After sampling, allows organizer to fill spots if anyone declines lottery| EntrantListActivity|
|Has a button that takes you to the geolocation page||
|Has a button that shows QR code that organizer can share||
|Has a button that takes you to the list of all entrants||

### EntrantListActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows all event participants|Event|
|Allows organizer to export participant list to a CSV file|OrganizerEventActivity|

### GeolocationActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows map of participants of the event|Event|
||OrganizerEventActivity|

### AdminLoginActivity
| Responsibility| Collaborator|
|------------|----------|
|Login screen for admin|LoginVerifier|
|Takes in username and password|AdminHomeActivity|
|Goes to admin home page if successfully logged in||

### AdminHomeActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows statistics of app users and events|ProfileDB|
||EventDB|
||PicturesDB|

### ManageProfileActivity
| Responsibility| Collaborator|
|------------|----------|
|Screen where admin can view a profile and delete it|UserProfile|
||ManageProfileHandler |
||SearchActivity|

### ManageOrganizerActivity
| Responsibility| Collaborator|
|------------|----------|
|Screen where admin can view the profile of an organizer and delete it|UserProfile|
||ManageOrganizerHandler|
||SearchActivity|

### ManagePictureActivity
| Responsibility| Collaborator|
|------------|----------|
|Screen where admin can browse through uploaded posters and remove them|PicturesDB|
||ManageImageHandler|
||SearchActivity|

### AdminEventActivity
| Responsibility| Collaborator|
|------------|----------|
|Shows event screen from POV of Admin|Event|
|Has a button where admin can remove uploaded poster|ManageImageHandler|
|Enables admin to delete the event |ManageEventHandler|
|| SearchActivity|

# Controllers

### LoginVerifier
| Responsibility| Collaborator|
|------------|----------|
|Verifies if the (admin) user has entered the correct credentials |ProfileDB|
|Show the AdminHomeActivity if successfully logged in |AdminHomeActivity|

### SignUpValidator
| Responsibility| Collaborator|
|------------|----------|
|Verifies if the entered details are of the correct format| UserProfile|
|Adds user details to ProfileDB if successfully signed up if device doesnt already exist|ProfileDB |
||DeviceAuthenticator |

### DeviceAuthenticator
| Responsibility| Collaborator|
|------------|----------|
|Logs user in if current device is registered |ProfileDB|
|Adds new device if a user successfully signs up| SignUpValidator|
|| HomeActivity|

### ProfileEditHandler
| Responsibility| Collaborator|
|------------|----------|
|Modifies user details if changed| UserProfile|

### QREventLinker
| Responsibility| Collaborator|
|------------|----------|
|Links a QR code to an Event| QRDB|
|Adds a new QR code when generated||

### EventActionHandler
| Responsibility| Collaborator|
|------------|----------|
|Create EventUserLink and update Event userCollection and UserProfile eventCollection when join (waitlist) button is clicked| UserProfile |
|Delete EventUserLink from Event userCollection and UserProfile eventCollection when leave (waitlist) button is clicked| Event|
|Change status according to button pressed (accept/decline) in Event userCollection and UserProfile eventCollection| EventUserLink |
|Change status to cancelled in Event userCollection and UserProfile eventCollection if organizer cancels user||
|Samples the entrants in the waiting list||

### EventActivityController
| Responsibility| Collaborator|
|------------|----------|
|Checks status and decides which view is shown|UserProfile|
||EventInitialActivity|
||EventWaitListActivity|
||EventSampledActivity|
||OrganizerEventActivity|
||AdminEventActivity|
||NotificationsActivity|

### CreateEventHandler
| Responsibility| Collaborator|
|------------|----------|
| Handles the creation of events| Event|
||EventDB|

### EditPosterHandler
| Responsibility| Collaborator|
|------------|----------|
|Adds a new poster for an event | PicturesDB|
|Modifies current poster of an event if changed|OrganizerEventActivity|
|Deletes old poster if a new poster is set||

### ManageProfileHandler 
| Responsibility| Collaborator|
|------------|----------|
|Deletes a UserProfile if account is deleted| ProfileDB|
|Deletes all events associated with that user| EventDB|
|||

### ManageOrganizerHandler
| Responsibility| Collaborator|
|------------|----------|
|Deletes organizers UserProfile if account is deleted| ProfileDB|
|Deletes all events associated with that organizer| EventDB|

### ManageEventHandler
| Responsibility| Collaborator|
|------------|----------|
|Deletes all EventUserLinks associated with that Event if deleted |EventDB|
||ProfileDB|
||ManageImageHandler|

### ManageImageHandler
| Responsibility| Collaborator|
|------------|----------|
|Deletes the picture if deleted| PicturesDB|

