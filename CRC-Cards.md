# Origin Kickoff - Event Lottery System CRC Cards

## User / Entrant / Organizer / Admin

### User
**Responsibilities** | **Collaborators**
---|---
Store user profile (device ID, name, email, phone) | FirebaseUserService
Store notification preferences (marketing, service) | NotificationService
Store role flags (is_organizer, is_admin) | SessionManager
Manage created_at and updated_at timestamps | FirebaseFirestore
Support Firebase serialization with PropertyName annotations | FirebaseFirestore

### Entrant
**Responsibilities** | **Collaborators**
---|---
Represent user registration for specific event | Event
Store entrant status (pending, accepted, enrolled, cancelled) | EntrantStatus
Link user_id to event_id | WaitingListEntry
Store name and email for display | User
Support status transitions during lottery | EntrantRepository

### EntrantStatus
**Responsibilities** | **Collaborators**
---|---
Define valid entrant states (PENDING, ACCEPTED, FINAL_ENROLLED, CANCELLED) | Entrant
Provide enum-based type safety | EntrantRepository

## Event Management

### Event
**Responsibilities** | **Collaborators**
---|---
Store event metadata (name, description, category, price) | FirebaseEventService
Store organizer information (id, display name) | User
Manage event date and registration window (start/end times) | CreateEventActivity
Store capacity and selection size for lottery | LotteryOrchestrator
Track waitlist count and optional waitlist limit | WaitingListService
Store location data (address, lat/lon, place ID) | EventLocation
Manage poster and QR code (URL and Base64) | ImageStorage
Store geolocation requirement flag | WaitingListEntry
Track lottery status and criteria | LotteryResult
Support serialization for Firestore and Intent passing | FirebaseFirestore

### EventLocation
**Responsibilities** | **Collaborators**
---|---
Store location address and coordinates | Event
Store optional Google Places ID | LocationSearchActivity
Provide serializable location wrapper | LocationPickerActivity
Support geolocation validation | WaitingListService

## Waiting List & Lottery

### WaitingListEntry
**Responsibilities** | **Collaborators**
---|---
Link user to event with composite document ID | Event, User
Store join timestamp and source (qr/list) | WaitingListService
Track entry state (active/left) | WaitingListService
Store optional geolocation (lat, lon, precision) | Geolocation
Track location consent flag | WaitingListService
Generate composite document ID from event and user | FirebaseFirestore

### WaitingListService
**Responsibilities** | **Collaborators**
---|---
Add/remove users from event waiting lists | WaitingListEntry
Check if user is on waiting list | FirebaseFirestore
Enforce optional waiting list capacity limits | Event
Increment/decrement event waitlist counters | Event
Query active waiting list entries | LotteryService
Support location-based entry tracking | EventLocation
Run transactional join/leave operations | FirebaseFirestore

### LotteryService
**Responsibilities** | **Collaborators**
---|---
Conduct lottery draws using specified method | LotteryMethod
Implement pure random selection (Fisher-Yates) | SecureRandom
Implement early-priority weighted selection | WaitingListEntry
Select winners from active waiting list entries | WaitingListService
Return ordered list of winner user IDs | LotteryOrchestrator

### LotteryMethod
**Responsibilities** | **Collaborators**
---|---
Define lottery selection algorithms (RANDOM, EARLY_PRIORITY_RANDOM) | LotteryService
Provide enum-based method selection | LotteryOrchestrator

### LotteryResult
**Responsibilities** | **Collaborators**
---|---
Record lottery draw metadata and outcomes | LotteryOrchestrator
Store event ID and conduct timestamp | Event
Store lottery method used | LotteryMethod
Track total entrants and number of winners | WaitingListService
Store ordered winner IDs list | User
Store all entrant IDs for audit trail | WaitingListService
Record organizer who conducted the draw | User

### LotteryOrchestrator
**Responsibilities** | **Collaborators**
---|---
Coordinate complete lottery workflow | LotteryService
Validate lottery hasn't already been conducted | LotteryResult
Validate active entrants exist | WaitingListService
Execute lottery draw | LotteryService
Persist lottery results to Firestore | LotteryResult
Update event lottery status | Event
Create invitation status records for winners | InvitationStatus
Trigger lottery result notifications | NotificationService

### InvitationStatus
**Responsibilities** | **Collaborators**
---|---
Track lottery winner invitation state | LotteryResult
Store invitation status (chosen/cancelled/enrolled) | User
Record invitation and response timestamps | FirebaseFirestore
Link event and user IDs | Event, User

## Notifications

### NotificationItem
**Responsibilities** | **Collaborators**
---|---
Store notification metadata (title, message, timestamp) | NotificationService
Categorize notification types (result, update, general) | NotificationService
Link to related event and user | Event, User
Track read/unread status | NotificationsActivity
Store server creation timestamp | FirebaseFirestore

### NotificationLog
**Responsibilities** | **Collaborators**
---|---
Record notification broadcast events | NotificationService
Store sender information | User
Track delivery status and timestamps | FirebaseFirestore
Link to target users and events | User, Event

### NotificationService
**Responsibilities** | **Collaborators**
---|---
Retrieve notifications for specific user | User
Listen to real-time notification updates | FirebaseFirestore
Create notification documents | NotificationItem
Mark notifications as read | NotificationsActivity
Handle composite index fallback for queries | FirebaseFirestore
Support client-side sorting when index missing | NotificationItem

## Firebase Services

### FirebaseEventService
**Responsibilities** | **Collaborators**
---|---
Fetch events with open registration windows | Event
Query published events from Firestore | FirebaseFirestore
Parse event documents to Event objects | Event
Provide debug fallback for missing indexes | FirebaseFirestore
Listen to real-time event updates | MainActivity

### FirebaseUserService
**Responsibilities** | **Collaborators**
---|---
Subscribe to live user collection updates | User
Parse user documents from Firestore | User
Support admin user management operations | AdminUsersActivity
Delete user documents | FirebaseFirestore

### DeclineResamplingService
**Responsibilities** | **Collaborators**
---|---
Handle declined invitation resampling | InvitationStatus
Select replacement winners from waiting list | LotteryService
Update invitation statuses | InvitationStatus
Trigger replacement notifications | NotificationService

## UI Activities

### SplashActivity
**Responsibilities** | **Collaborators**
---|---
Route users based on registration status | User
Check device ID against Firestore users | FirebaseFirestore
Support legacy document ID lookup | User
Fallback to field-based device ID query | User
Navigate to admin/main/signup based on user type | AdminMainActivity, MainActivity, SignUpActivity

### SignUpActivity
**Responsibilities** | **Collaborators**
---|---
Collect new user profile information | User
Validate user input (name, email, phone) | FormValidation
Create new user document in Firestore | FirebaseFirestore
Link device ID to user profile | DeviceUtils
Navigate to main activity after signup | MainActivity
Support admin quick signin | AdminMainActivity

### MainActivity
**Responsibilities** | **Collaborators**
---|---
Display feed of available events | Event
Filter events by category, date, location | EventAdapter
Search events by name/description | FirebaseEventService
Navigate to event details | EventDetailActivity
Navigate to QR scanner | ScanActivity
Navigate to profile and notifications | ProfileActivity, NotificationsActivity
Show admin switch button for admin users | AdminMainActivity, SessionManager

### AdminMainActivity
**Responsibilities** | **Collaborators**
---|---
Provide admin dashboard with management options | AdminNavHelper
Navigate to event management | AdminEventsActivity
Navigate to user management | AdminUsersActivity
Navigate to image management | AdminImagesActivity
Navigate to notification logs | AdminLogsActivity
Support switch to user mode | SessionManager, MainActivity

### CreateEventActivity
**Responsibilities** | **Collaborators**
---|---
Collect event metadata from organizer | Event
Handle date/time picker dialogs | DatePickerDialog, TimePickerDialog
Upload and preview event posters | ImageStorage
Configure registration windows | Event
Configure waiting list limits | Event
Configure geolocation requirements | EventLocation
Generate QR codes for events | QRCodeGenerator
Validate and save event to Firestore | FirebaseEventService

### EditEventActivity
**Responsibilities** | **Collaborators**
---|---
Load existing event data | Event
Update event fields | FirebaseEventService
Preserve QR code and poster | ImageStorage
Validate and save changes | FirebaseFirestore

### EventDetailActivity
**Responsibilities** | **Collaborators**
---|---
Display complete event information | Event
Show event poster and details | ImageStorage
Provide join/leave waiting list actions | WaitingListService
Handle geolocation permission requests | LocationPermission
Show organizer information | User
Display registration window status | Event

### MyEventsActivity
**Responsibilities** | **Collaborators**
---|---
Display events created by current organizer | Event
Show organized events with management options | FirebaseEventService
Navigate to lottery management | ManageLotteryActivity
Navigate to entrant management | OrganizerEntrantsActivity
Navigate to event editing | EditEventActivity

### WaitingListActivity
**Responsibilities** | **Collaborators**
---|---
Display users on event waiting list | WaitingListEntry
Show entrant locations on map | GoogleMap, MapMarkerUtil
Filter entrants by status | EntrantStatus
Support entrant removal by organizer | WaitingListService

### ManageLotteryActivity
**Responsibilities** | **Collaborators**
---|---
Configure and execute lottery draw | LotteryOrchestrator
Select lottery method | LotteryMethod
Display lottery results | LotteryResult
Manage winner invitations | InvitationStatus
Handle declined invitation resampling | DeclineResamplingService

### ManageInvitationsActivity
**Responsibilities** | **Collaborators**
---|---
Display user's pending invitations | InvitationStatus
Support accept/decline actions | InvitationStatus
Update invitation response timestamps | FirebaseFirestore
Trigger resampling on decline | DeclineResamplingService

### ManageNotificationsActivity
**Responsibilities** | **Collaborators**
---|---
Send broadcast notifications to event entrants | NotificationService
Compose notification title and message | NotificationItem
Target specific user groups | User
Create notification log entries | NotificationLog

### NotificationsActivity
**Responsibilities** | **Collaborators**
---|---
Display user's notification inbox | NotificationItem
Mark notifications as read | NotificationService
Navigate to related events | Event
Filter by notification type | NotificationItem

### ProfileActivity
**Responsibilities** | **Collaborators**
---|---
Display current user profile | User
Navigate to edit profile | EditProfileActivity
Manage notification preferences | User
Display user role information | User

### EditProfileActivity
**Responsibilities** | **Collaborators**
---|---
Update user profile fields | User
Save changes to Firestore | FirebaseUserService
Validate email and phone formats | FormValidation

### ScanActivity
**Responsibilities** | **Collaborators**
---|---
Activate device camera for QR scanning | CameraX
Process QR codes using ML Kit | BarcodeScanner
Extract event ID from QR codes | QRCodeGenerator
Navigate to scanned event details | EventDetailActivity
Handle camera permissions | PermissionManager

### LocationPickerActivity
**Responsibilities** | **Collaborators**
---|---
Display interactive map for location selection | GoogleMap
Handle map marker placement | MapMarkerUtil
Reverse geocode coordinates to addresses | Geocoder
Return selected location to caller | EventLocation

### LocationSearchActivity
**Responsibilities** | **Collaborators**
---|---
Search locations using Google Places API | PlacesClient
Display location suggestions | LocationSuggestionsAdapter
Return selected place to caller | EventLocation

### MapViewActivity
**Responsibilities** | **Collaborators**
---|---
Display event location on map | GoogleMap
Show event details overlay | Event
Provide navigation options | EventLocation

## Admin Activities

### AdminEventsActivity
**Responsibilities** | **Collaborators**
---|---
List all events in system | Event
Browse event details | EventDetailActivity
Delete events (with confirmation) | FirebaseFirestore
Navigate using admin bottom bar | AdminNavHelper

### AdminUsersActivity
**Responsibilities** | **Collaborators**
---|---
List all registered users | User
View user profiles | AdminUserProfileActivity
Delete users (with confirmation) | FirebaseUserService
Navigate using admin bottom bar | AdminNavHelper

### AdminUserProfileActivity
**Responsibilities** | **Collaborators**
---|---
Display detailed user information | User
Show user's event history | Event
Support user deletion | FirebaseUserService

### AdminImagesActivity
**Responsibilities** | **Collaborators**
---|---
Browse all uploaded event posters | ImageStorage
View full-size images | ImageViewerActivity
Delete inappropriate images | FirebaseStorage
Navigate using admin bottom bar | AdminNavHelper

### AdminLogsActivity
**Responsibilities** | **Collaborators**
---|---
Display notification broadcast history | NotificationLog
Filter logs by date/event/user | NotificationLog
View log details | NotificationItem
Navigate using admin bottom bar | AdminNavHelper

### ImageViewerActivity
**Responsibilities** | **Collaborators**
---|---
Display full-screen image | Bitmap
Support image URL and Base64 sources | ImageDecoder
Provide zoom and pan controls | ImageView

## Adapters

### EventAdapter
**Responsibilities** | **Collaborators**
---|---
Bind Event objects to RecyclerView cards | Event
Display event posters using Glide | ImageStorage
Show event status messages | Event
Handle event card clicks | OnEventClickListener
Support admin delete button | AdminEventsActivity
Color-code lottery selection status | LotteryResult

### EntrantAdapter
**Responsibilities** | **Collaborators**
---|---
Display entrant list items | Entrant
Show entrant status badges | EntrantStatus
Handle entrant selection | OrganizerEntrantsActivity

### WaitingListAdapter
**Responsibilities** | **Collaborators**
---|---
Display waiting list entries | WaitingListEntry
Show join timestamps | WaitingListEntry
Support organizer removal actions | WaitingListService

### InvitationAdapter
**Responsibilities** | **Collaborators**
---|---
Display invitation cards | InvitationStatus
Show event details for invitations | Event
Handle accept/decline actions | ManageInvitationsActivity

### NotificationAdapter
**Responsibilities** | **Collaborators**
---|---
Bind NotificationItem to list items | NotificationItem
Highlight unread notifications | NotificationItem
Handle notification clicks | NotificationsActivity

### UserAdapter / UsersAdapter
**Responsibilities** | **Collaborators**
---|---
Display user list items | User
Show user roles (admin, organizer) | User
Handle user selection clicks | AdminUsersActivity

### OrganizedEventAdapter
**Responsibilities** | **Collaborators**
---|---
Display events created by organizer | Event
Show event management actions | MyEventsActivity
Navigate to lottery and entrant management | ManageLotteryActivity

### NotificationLogAdapter
**Responsibilities** | **Collaborators**
---|---
Display notification broadcast logs | NotificationLog
Show sender and recipient information | User
Format timestamps | NotificationLog

### WinnersAdapter
**Responsibilities** | **Collaborators**
---|---
Display lottery winners list | LotteryResult
Show winner acceptance status | InvitationStatus
Support winner management actions | ManageLotteryActivity

### AdminImageAdapter
**Responsibilities** | **Collaborators**
---|---
Display uploaded image thumbnails | ImageStorage
Handle image deletion requests | AdminImagesActivity
Open full-size image viewer | ImageViewerActivity

### LocationSuggestionsAdapter
**Responsibilities** | **Collaborators**
---|---
Display location search results | PlacesPrediction
Handle location selection | LocationSearchActivity

### InvitationsPagerAdapter
**Responsibilities** | **Collaborators**
---|---
Manage invitation tabs (pending/accepted/declined) | ViewPager
Filter invitations by status | InvitationStatus

## Repositories

### EntrantRepository
**Responsibilities** | **Collaborators**
---|---
Provide LiveData for entrant lists | Entrant
Manage in-memory entrant cache | MutableLiveData
Support entrant status updates | EntrantStatus
Provide entrant cancellation operations | OrganizerEntrantsViewModel

### UserRepository
**Responsibilities** | **Collaborators**
---|---
Cache current user data | User
Provide user data access layer | ViewModel
Sync with Firestore user collection | FirebaseUserService

## Utilities & Helpers

### SessionManager
**Responsibilities** | **Collaborators**
---|---
Track forced user mode flag for admins | AdminMainActivity
Provide runtime-only session state | MainActivity
Reset on app process termination | AppLifecycle

### AdminNavHelper
**Responsibilities** | **Collaborators**
---|---
Setup admin bottom navigation bar | AdminMainActivity
Handle tab selection highlighting | Tab
Navigate between admin sections | AdminActivity

### QRCodeGenerator
**Responsibilities** | **Collaborators**
---|---
Generate QR code Bitmaps from event IDs | Event
Encode event data in QR format | ZXing
Support Base64 encoding for storage | FirebaseStorage

### DeviceUtils
**Responsibilities** | **Collaborators**
---|---
Retrieve Android device ID (ANDROID_ID) | Settings.Secure
Provide device identification for user lookup | User

### MapMarkerUtil
**Responsibilities** | **Collaborators**
---|---
Add markers to Google Maps | GoogleMap
Customize marker appearance | MarkerOptions
Handle marker click events | WaitingListActivity

### OrganizerEntrantsViewModel
**Responsibilities** | **Collaborators**
---|---
Provide LiveData for entrant management | EntrantRepository
Handle entrant cancellation logic | EntrantStatus
Expose UI state to OrganizerEntrantsActivity | LiveData

### Geolocation
**Responsibilities** | **Collaborators**
---|---
Request location permissions | PermissionManager
Retrieve current device coordinates | FusedLocationProvider
Calculate distance between coordinates | Haversine
Validate user proximity to event location | EventLocation

### ImageStorage
**Responsibilities** | **Collaborators**
---|---
Upload images to Firebase Storage | FirebaseStorage
Generate download URLs | FirebaseStorage
Encode/decode Base64 images | Base64
Provide image caching | Glide

### FormValidation
**Responsibilities** | **Collaborators**
---|---
Validate email format | EditProfileActivity
Validate phone number format | SignUpActivity
Check required field completion | CreateEventActivity

### DatePickerDialog / TimePickerDialog
**Responsibilities** | **Collaborators**
---|---
Display date selection UI | CreateEventActivity
Display time selection UI | EditEventActivity
Return selected date/time to caller | Event

### PermissionManager
**Responsibilities** | **Collaborators**
---|---
Request runtime permissions | ScanActivity
Handle permission results | EventDetailActivity
Check permission grant status | Geolocation

