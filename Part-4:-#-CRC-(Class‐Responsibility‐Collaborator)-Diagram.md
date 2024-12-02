# CRC (Class-Responsibility-Collaborator) Diagram

---

## AdminActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide an interface for administrators to manage events and users      | AdminEventsActivity, AdminUsersActivity |
| Navigate between event management and user management                   | -                                       |
| Initialize admin-specific features                                      | -                                       |

---

## AdminEventAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Bind event data to RecyclerView items for admin view                    | Event                                   |
| Handle item click events to view event details                          | AdminEventDetailActivity                |

---

## AdminEventDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display detailed information about a specific event to admin            | Event, EventController                  |
| Allow admin to edit or delete the event                                 | EventController                         |
| Handle UI interactions for event management                             | -                                       |

---

## AdminEventsActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display a list of all events to the admin                               | AdminEventAdapter, EventController      |
| Allow admin to select an event to view details                          | AdminEventDetailActivity                |
| Refresh and synchronize event data                                      | EventRepository                         |

---

## AdminUserAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Bind user data to RecyclerView items for admin view                     | User                                    |
| Handle item click events to view user details                           | AdminUserDetailActivity                 |

---

## AdminUserDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display detailed information about a specific user to admin             | User, UserController                    |
| Allow admin to edit or delete the user                                  | UserController                          |
| Handle UI interactions for user management                              | -                                       |

---

## AdminUsersActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display a list of all users to the admin                                | AdminUserAdapter, UserController        |
| Allow admin to select a user to view details                            | AdminUserDetailActivity                 |
| Refresh and synchronize user data                                       | UserRepository                          |

---

## App

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Entry point of the application                                          | -                                       |
| Initialize global application state                                     | -                                       |

---

## CreateUserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow new users to create their profiles                                | UserController, UserRepository          |
| Collect user information (name, email, phone, profile picture)          | -                                       |
| Validate user input                                                     | -                                       |
| Upload profile picture to storage                                       | UserController                          |
| Save user data to database                                              | UserController                          |

---

## DataCallback

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Define a generic callback interface for asynchronous data operations    | -                                       |
| Handle success and error scenarios                                      | -                                       |

---

## EditEventActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to edit existing event details                         | EventController, EventRepository        |
| Collect updated event information from organizer                        | -                                       |
| Validate updated event data                                             | -                                       |
| Upload new event poster image if changed                                | EventController                         |
| Save updated event data to database                                     | EventController                         |

---

## EditUserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow users to edit their profile information                           | UserController, UserRepository          |
| Collect updated user information (name, email, phone, profile picture)  | -                                       |
| Validate updated user input                                             | -                                       |
| Upload new profile picture if changed                                   | UserController                          |
| Save updated user data to database                                      | UserController                          |

---

## Entrant

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a user who participates in events                             | User, Event                             |
| Join or leave event waiting lists                                       | EventController, WaitingListAdapter     |
| Accept or decline event invitations                                     | EventController                         |
| Receive notifications about event status                                | NotificationController                  |

---

## Event

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent an event within the system                                    | Facility, User                          |
| Store event details (name, description, dates, capacity, etc.)          | -                                       |
| Manage participant lists (waiting, selected, confirmed, cancelled)      | EventController                         |
| Handle event draw and participant selection                             | EventController                         |
| Maintain event status (e.g., whether draw has occurred)                 | -                                       |

---

## EventAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Bind event data to RecyclerView items                                   | Event                                   |
| Handle item click events to view event details                          | EventDetailActivity                     |
| Display event images and basic information                              | -                                       |

---

## EventController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage CRUD operations for events                                       | EventRepository                         |
| Handle participant management (add/remove participants)                 | UserController                          |
| Perform event draw and redraw for participant selection                 | NotificationController                  |
| Validate event data                                                     | -                                       |
| Refresh and synchronize event data                                      | EventRepository                         |
| Get events based on user participation status                           | -                                       |

---

## EventDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display detailed event information to users                             | Event, EventController                  |
| Allow users to join or leave the event waiting list                     | EventController                         |
| Show user's participation status in the event                           | -                                       |
| Allow organizers to manage the event if they are the organizer          | -                                       |
| Handle UI interactions for event actions                                | -                                       |

---

## EventParticipantsListActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display different participant lists (waiting, selected, confirmed)      | Event, UserController, WaitingListAdapter |
| Allow organizers to manage participants (cancel entrants)               | EventController                         |
| Refresh participant data                                                | -                                       |
| Handle UI interactions for participant management                       | -                                       |

---

## EventRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for events                            | FirebaseFirestore, FirebaseStorage      |
| Upload event images and QR codes                                        | FirebaseStorage                         |
| Convert event objects to hash maps for database storage                 | -                                       |
| Synchronize local events list with database                             | -                                       |
| Delete events from the repository                                       | -                                       |

---

## Facility

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a facility associated with an organizer                       | User                                    |
| Store facility details (name, location, organizer ID)                   | -                                       |

---

## FacilityProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to create their facility profile                       | UserController                          |
| Collect facility information (name, location)                           | -                                       |
| Validate facility input                                                 | -                                       |
| Save facility data to user's profile                                    | UserController                          |

---

## MainActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Entry point activity for the application                                | UserController, AdminActivity, UserHomeActivity |
| Determine user role and navigate accordingly                            | -                                       |
| Check and request necessary permissions (location, notifications)       | -                                       |
| Start notification listener service                                     | NotificationListenerService             |

---

## ManageFacilityProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to update their facility profile                       | UserController, EventController         |
| Collect updated facility information                                    | -                                       |
| Validate facility input                                                 | -                                       |
| Update facility data in user's profile and associated events            | UserController, EventController         |

---

## MapActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display participant locations on a map                                  | EventController, Google Maps API        |
| Fetch participant location data from events                             | EventController                         |
| Handle map interactions and markers                                     | -                                       |
| Provide navigation back to event details                                | -                                       |

---

## Notification

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a notification object within the system                       | -                                       |
| Store notification details (message, timestamp, read status, event ID)  | -                                       |
| Generate unique notification IDs                                        | -                                       |

---

## NotificationAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Bind notification data to RecyclerView items                            | Notification                            |
| Handle item click events to mark notifications as read                  | NotificationController                  |
| Display notification messages and timestamps                            | -                                       |

---

## NotificationCenterActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display a list of notifications to the user                             | NotificationController, NotificationAdapter |
| Allow users to mark notifications as read                               | NotificationController                  |
| Provide navigation back to previous screens                             | -                                       |

---

## NotificationController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage fetching and updating notifications from the database            | NotificationRepository                  |
| Mark notifications as read                                              | NotificationRepository                  |
| Send notifications to users                                             | NotificationRepository                  |

---

## NotificationListenerService

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Background service to listen for new notifications                      | FirebaseFirestore                       |
| Display system notifications when new notifications arrive              | NotificationUtils                       |
| Mark notifications as read after displaying                             | NotificationController                  |
| Run as a foreground service to ensure persistence                       | -                                       |

---

## NotificationRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for notifications                     | FirebaseFirestore                       |
| Add notifications to the database                                       | -                                       |
| Fetch unread notifications for a user                                   | -                                       |
| Update notification read status in the database                         | -                                       |

---

## NotificationUtils

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Utility class to create and display system notifications                | NotificationManager, PendingIntent      |
| Create notification channels                                            | -                                       |
| Build and send notification objects                                     | -                                       |
| Check and request notification permissions                              | -                                       |

---

## OrganizerActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Main activity for organizers to manage their events                     | EventController, EventAdapter           |
| Display a list of organizer's events                                    | EventAdapter                            |
| Provide options to create new events or manage facility profile         | OrganizerCreateEvent, ManageFacilityProfileActivity |
| Handle navigation and UI interactions                                   | -                                       |

---

## OrganizerCreateEvent

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to create new events                                   | EventController, UserController         |
| Collect event details (name, dates, capacity, description, image)       | -                                       |
| Validate event input                                                    | -                                       |
| Upload event poster image if provided                                   | EventController                         |
| Save new event to the database                                          | EventController                         |

---

## QRCodeController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Process scanned QR codes                                                | QRScanActivity                          |
| Extract event ID from QR code content                                   | -                                       |
| Handle QR code scanning results                                         | QRScanActivity, EventController         |

---

## QRScanActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Activity to scan QR codes using device camera                           | ZXing library, QRCodeController         |
| Initiate QR code scanning process                                       | -                                       |
| Handle scan results and errors                                          | QRCodeController                        |
| Navigate to event details upon successful scan                          | EventDetailActivity                     |

---

## User

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a user within the system                                      | UserController                          |
| Store user information (ID, name, email, phone, profile picture)        | -                                       |
| Store user roles and facility information                               | Facility                                |
| Maintain user location data                                             | UserController                          |
| Manage notification preferences                                         | -                                       |

---

## UserController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage user operations (create, read, update, delete)                   | UserRepository                          |
| Validate user data                                                      | -                                       |
| Handle profile picture uploads and deletions                            | UserRepository                          |
| Update user location data                                               | UserRepository                          |
| Fetch user data for other controllers                                   | -                                       |

---

## UserHomeActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Main activity for users                                                 | EventController, EventAdapter           |
| Display user's events based on participation status                     | -                                       |
| Provide navigation to profile, organizer, notifications, and QR scan    | UserProfileActivity, OrganizerActivity, NotificationCenterActivity, QRScanActivity |
| Start notification listener service                                     | NotificationListenerService             |

---

## UserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display user's profile information                                      | UserController                          |
| Allow users to edit their profile                                       | EditUserProfileActivity                 |
| Show profile picture and user details                                   | -                                       |
| Handle notification preference changes                                  | UserController                          |

---

## UserRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for users                             | FirebaseFirestore, FirebaseStorage      |
| Upload profile pictures to storage                                      | FirebaseStorage                         |
| Convert user objects to hash maps for database storage                  | -                                       |
| Synchronize local users list with database                              | -                                       |
| Update user location data in the database                               | -                                       |

---

## WaitingListAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Bind participant data to RecyclerView items in participant lists        | User                                    |
| Handle cancel entrant actions for organizers                            | EventController                         |
| Display participant information (name, email, phone, profile image)     | -                                       |
| Adjust UI based on current participant list type                        | -                                       |

---