# Event Lottery System - CRC Cards&#x20;



## Participant / Organizer / Admin

### Participant Profile

| **Responsibilities**                                | **Collaborators**   |
| --------------------------------------------------- | ------------------- |
| Store participant name, email, phone, and device ID | Authentication      |
| Update personal information                         | UserDataStore       |
| Delete profile upon request                         | UserDataStore       |
| Manage notification preferences                     | NotificationService |
| View personal history of events and outcomes        | EventDataStore      |

---

### Participant Event Actions

| **Responsibilities**                    | **Collaborators** |
| --------------------------------------- | ----------------- |
| Browse and filter available events      | EventDataStore    |
| Join or leave an event’s waiting list   | WaitingList       |
| Accept or decline invitations           | Invitation        |
| View total participants for an event    | WaitingList       |
| View lottery selection criteria summary | EventDataStore    |

---

### Organizer Account

| **Responsibilities**                       | **Collaborators**  |
| ------------------------------------------ | ------------------ |
| Create, edit, and publish events           | Event              |
| Configure registration window and capacity | RegistrationWindow |
| Configure waiting list limits              | RegistrationWindow |
| Configure geolocation requirements         | Geolocation        |
| Upload or update event posters             | ImageStorage       |

---

### Organizer Operations

| **Responsibilities**                       | **Collaborators**   |
| ------------------------------------------ | ------------------- |
| View entrant/chosen/cancelled/final lists  | EventDataStore      |
| Trigger lottery draws                      | LotteryService      |
| Send notifications to participants         | NotificationService |
| Cancel participants / manage reassignments | WaitingList         |
| View join locations on a map               | Geolocation         |

---

### AdminAccount

| **Responsibilities**                     | **Collaborators**   |
| ---------------------------------------- | ------------------- |
| Remove events violating policy           | EventDataStore      |
| Remove participant/organizer profiles    | UserDataStore       |
| Remove uploaded images                   | ImageStorage        |
| Browse and search events/profiles/images | EventDataStore      |
| Review and audit notification logs       | NotificationService |

---

## Main Entities

### Event

| **Responsibilities**                                             | **Collaborators**  |
| ---------------------------------------------------------------- | ------------------ |
| Hold event metadata (title, description, schedule, venue, price) | EventDataStore     |
| Link to organizer owner                                          | OrganizerAccount   |
| Reference poster image                                           | ImageStorage       |
| Hold registration window and capacity                            | RegistrationWindow |
| Expose waiting list and selected lists                           | WaitingList        |

---

### Event Access

| **Responsibilities**                  | **Collaborators** |
| ------------------------------------- | ----------------- |
| Hold geolocation requirement flag     | Geolocation       |
| Generate shareable deep link for QR   | QRScanner         |
| Provide read access hooks for clients | EventDataStore    |

---

### RegistrationWindow

| **Responsibilities**                         | **Collaborators** |
| -------------------------------------------- | ----------------- |
| Track registration open and close timestamps | Event             |
| Validate whether registration is open        | EventDataStore    |
| Indicate when lottery draw is allowed        | LotteryService    |

---

### Waiting List

| **Responsibilities**                             | **Collaborators**        |
| ------------------------------------------------ | ------------------------ |
| Record participants who expressed interest       | ParticipantParticipation |
| Enforce optional maximum participants constraint | Event                    |
| Provide randomizable pool to lottery             | LotteryService           |
| Remove participants who cancel or are cancelled  | OrganizerOperations      |
| Record/verify join location if required          | Geolocation              |

---

### Invitation

| **Responsibilities**                              | **Collaborators**   |
| ------------------------------------------------- | ------------------- |
| Represent a time-bound offer to sign up           | LotteryService      |
| Track states: PENDING/ACCEPTED/DECLINED/CANCELLED | EventDataStore      |
| Lock acceptance when organizer cancels            | OrganizerOperations |
| Notify participant on state changes               | NotificationService |

---

## Services

### Lottery Service

| **Responsibilities**                             | **Collaborators**   |
| ------------------------------------------------ | ------------------- |
| Randomly sample N participants from waiting list | WaitingList         |
| Create invitations for sampled participants      | Invitation          |
| Persist draw results and audit info              | EventDataStore      |
| Respect organizer rules and opt-outs             | OrganizerOperations |

---

### Lottery Refill Service

| **Responsibilities**                         | **Collaborators**   |
| -------------------------------------------- | ------------------- |
| Refill invitations on declines/cancellations | Invitation          |
| Provide selection criteria details           | EventDataStore      |
| Trigger follow-up notifications              | NotificationService |

---

### Notification Service

| **Responsibilities**                               | **Collaborators**   |
| -------------------------------------------------- | ------------------- |
| Send in-app and local notifications                | ParticipantProfile  |
| Notify winners and non-winners after a draw        | LotteryService      |
| Notify on organizer cancellations/refills          | OrganizerOperations |
| Respect participant notification preferences       | UserDataStore       |
| Write immutable notification logs for admin review | EventDataStore      |

---

### QR Scanner

| **Responsibilities**                      | **Collaborators** |
| ----------------------------------------- | ----------------- |
| Scan QR to open event details             | EventAccess       |
| Validate QR payload and deep link         | EventDataStore    |
| Support poster-to-event navigation        | ImageStorage      |
| Require authenticated app session to scan | Authentication    |

---

### Geolocation

| **Responsibilities**                               | **Collaborators**        |
| -------------------------------------------------- | ------------------------ |
| Capture participant geolocation at join time       | ParticipantParticipation |
| Verify join location against organizer rules       | OrganizerAccount         |
| Store/manage location data with waiting list entry | EventDataStore           |
| Expose map view data for organizer dashboard       | EventAccess              |

---

### Authentication

| **Responsibilities**                       | **Collaborators**  |
| ------------------------------------------ | ------------------ |
| Identify users by device ID                | ParticipantProfile |
| Gate actions requiring a signed-in session | QRScanner          |
| Support participant→organizer upgrade      | UserDataStore      |
| Elevate organizer/admin roles              | AdminAccount       |

---

### Image Storage

| **Responsibilities**                         | **Collaborators**  |
| -------------------------------------------- | ------------------ |
| Upload and fetch event poster images         | Event              |
| Upload and fetch profile/organization images | ParticipantProfile |
| List and delete images for admin moderation  | AdminAccount       |
| Store image metadata and storage paths       | Firebase           |

---

### Event Data Store

| **Responsibilities**                               | **Collaborators**   |
| -------------------------------------------------- | ------------------- |
| Persist and fetch events/waiting lists/invitations | Event               |
| Store lottery results and registration window data | LotteryService      |
| Provide organizer views (chosen/cancelled/final)   | OrganizerOperations |
| Export attendees to CSV                            | OrganizerOperations |
| Provide admin browsing and deletion of events      | AdminAccount        |

---

### User Data Store

| **Responsibilities**                             | **Collaborators**   |
| ------------------------------------------------ | ------------------- |
| Persist participant and organizer profiles       | ParticipantProfile  |
| Update and delete profiles                       | ParticipantProfile  |
| Manage notification preferences and device links | NotificationService |
| Provide admin browsing and deletion of profiles  | AdminAccount        |
| Support “become organizer” flow                  | OrganizerAccount    |

---

### Firebase

| **Responsibilities**                                         | **Collaborators**   |
| ------------------------------------------------------------ | ------------------- |
| Provide low-level CRUD to Auth/Firestore/Storage             | EventDataStore      |
| Handle real-time listeners for event/invite/location updates | NotificationService |
| Manage batched writes and transactions                       | LotteryService      |
| Centralize security rules and error mapping                  | AdminAccount        |

---

## UI Activities&#x20;

### Event List Activity

| **Responsibilities**                        | **Collaborators**   |
| ------------------------------------------- | ------------------- |
| Display list of events with search and sort | EventController     |
| Navigate to EventDetailActivity             | EventDetailActivity |
| Start QR scan flow from toolbar button      | QRScanner           |
| Navigate to CreateEventActivity (organizer) | OrganizerAccount    |

---

### Event Detail Activity

| **Responsibilities**                              | **Collaborators**     |
| ------------------------------------------------- | --------------------- |
| Display event details, poster, schedule, capacity | EventController       |
| Join/leave waiting list actions                   | WaitingListController |
| Show total participants and criteria              | WaitingListController |
| Open map to view join locations                   | GeolocationController |

---

### Profile Activity

| **Responsibilities**                 | **Collaborators**     |
| ------------------------------------ | --------------------- |
| Display and edit participant profile | ParticipantController |
| Manage notification preferences      | NotificationService   |
| View past event history              | EventController       |
| Delete account action                | UserDataStore         |

---

### Organizer Dashboard Activity

| **Responsibilities**                      | **Collaborators**   |
| ----------------------------------------- | ------------------- |
| View entrant/chosen/cancelled/final lists | EventController     |
| Trigger draw and refill                   | LotteryController   |
| Send broadcast notifications              | NotificationService |
| Export attendees to CSV                   | EventDataStore      |

---

### QR Scan Activity

| **Responsibilities**                       | **Collaborators** |
| ------------------------------------------ | ----------------- |
| Invoke camera scanner and parse payload    | QRScanner         |
| Route to EventDetailActivity via deep link | EventController   |
| Require logged-in session                  | Authentication    |

---

## Controllers&#x20;

### Event Controller

| **Responsibilities**             | **Collaborators** |
| -------------------------------- | ----------------- |
| Fetch, search, and sort events   | EventDataStore    |
| Load event details & poster refs | ImageStorage      |
| Create/edit/publish events       | OrganizerAccount  |
| Build deep links for navigation  | EventAccess       |

---

### Waiting List Controller

| **Responsibilities**                    | **Collaborators**   |
| --------------------------------------- | ------------------- |
| Join/leave waiting list operations      | WaitingList         |
| Provide counts and criteria to UI       | EventDataStore      |
| Enforce geolocation requirement         | Geolocation         |
| Cancel participant on organizer request | OrganizerOperations |

---

### Lottery Controller

| **Responsibilities**             | **Collaborators**    |
| -------------------------------- | -------------------- |
| Trigger draw and persist results | LotteryService       |
| Trigger refills and follow-ups   | LotteryRefillService |
| Summarize selection criteria     | EventDataStore       |
| Notify winners and non-winners   | NotificationService  |

---

### Participant Controller

| **Responsibilities**             | **Collaborators**   |
| -------------------------------- | ------------------- |
| Load and update profile fields   | UserDataStore       |
| Handle account deletion flow     | UserDataStore       |
| Toggle notification preferences  | NotificationService |
| Provide participant history view | EventDataStore      |

