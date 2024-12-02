# CRC (Class-Responsibility-Collaborator) Diagram

---

## AdminActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide admin interface to manage events and users                      | AdminEventsActivity, AdminUsersActivity |
| Navigate between event and user management                              | -                                       |

---

## AdminEventAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide a RecyclerView adapter for displaying events to admin           | Event, AdminEventDetailActivity         |

---

## AdminEventDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display detailed information of an event for admin                      | Event, EventController                  |
| Allow admin to modify or delete events                                  | EventController                         |

---

## AdminEventsActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display list of all events to admin                                     | EventController, AdminEventAdapter      |
| Allow admin to select events to view details                            | AdminEventDetailActivity                |

---

## AdminUserAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide a RecyclerView adapter for displaying users to admin            | User, AdminUserDetailActivity           |

---

## AdminUserDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display detailed information of a user for admin                        | User, UserController                    |
| Allow admin to modify or delete users                                   | UserController                          |

---

## AdminUsersActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display list of all users to admin                                      | UserController, AdminUserAdapter        |
| Allow admin to select users to view details                             | AdminUserDetailActivity                 |

---

## App

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Entry point of the application                                          | -                                       |

---

## CreateUserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow users to create their profile                                     | UserController, UserRepository          |
| Collect and validate user input                                         | -                                       |
| Upload profile picture                                                  | UserController                          |

---

## DataCallback

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Define a callback interface for data operations                         | -                                       |

---

## EditEventActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to edit event details                                  | EventController, EventRepository        |
| Update event data in the database                                       | EventController                         |

---

## EditUserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow users to edit their profile                                       | UserController, UserRepository          |
| Update user data in the database                                        | UserController                          |

---

## Entrant

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represents a user participating in events                               | Event, User                             |
| Join or leave events' waiting lists                                     | EventController, WaitingListAdapter     |

---

## Event

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represents an event in the system                                       | Facility, User                          |
| Manage event data and participant lists                                 | EventController, EventRepository        |

---

## EventAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide a RecyclerView adapter for displaying events                    | Event, EventDetailActivity              |

---

## EventController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage event operations such as create, update, delete                  | EventRepository, UserController         |
| Handle event participant lists and lottery draw                         | EventRepository, NotificationController |

---

## EventDetailActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display event details to users                                          | Event, EventController                  |
| Allow users to join or leave events                                     | EventController, UserController         |

---

## EventParticipantsListActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display lists of participants in an event                               | Event, UserController, WaitingListAdapter |
| Allow organizers to manage participants                                 | EventController                         |

---

## EventRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for events                            | FirebaseFirestore, FirebaseStorage      |
| Synchronize local event data with database                              | -                                       |

---

## Facility

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a facility associated with an organizer                       | User                                    |
| Store facility name and location                                        | -                                       |

---

## FacilityProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to create or update their facility profile             | UserController, Facility                |
| Collect and validate facility information                               | -                                       |

---

## MainActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Entry point activity; allows selection of user or admin mode            | UserController, AdminActivity, UserHomeActivity |
| Check and request permissions                                           | -                                       |

---

## ManageFacilityProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to manage their facility profile                       | UserController, EventController         |
| Update facility information in user and events                          | EventController, UserController         |

---

## MapActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display participant locations on a map                                  | EventController, GoogleMap API          |
| Fetch participant locations from events                                 | EventController                         |

---

## Notification

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a notification in the system                                  | -                                       |
| Store notification data (message, timestamp, read status)               | NotificationController                  |

---

## NotificationAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide adapter to display notifications in a list                      | Notification                            |

---

## NotificationCenterActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display list of notifications to the user                               | NotificationController, NotificationAdapter |
| Allow users to mark notifications as read                               | NotificationController                  |

---

## NotificationController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage sending and receiving notifications                              | NotificationRepository, UserController  |
| Fetch unread notifications for a user                                   | NotificationRepository                  |

---

## NotificationListenerService

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Background service to listen for new notifications                      | FirebaseFirestore                       |
| Display system notifications when new notifications are received        | NotificationUtils                       |

---

## NotificationRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for notifications                     | FirebaseFirestore                       |
| Add notifications to the database                                       | -                                       |

---

## NotificationUtils

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Utility class to create and display system notifications                | NotificationManager, PendingIntent      |

---

## OrganizerActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Main activity for event organizers                                      | EventController, EventAdapter           |
| Display organizer's events and provide options to manage them           | -                                       |

---

## OrganizerCreateEvent

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Allow organizers to create new events                                   | EventController, UserController         |
| Collect and validate event information                                  | -                                       |

---

## QRCodeController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle QR code scanning and processing                                  | QRScanActivity, EventController         |

---

## QRScanActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Activity to scan QR codes                                               | QRCodeController, ZXing library         |
| Start camera and handle scan results                                    | QRCodeController                        |

---

## User

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Represent a user in the system                                          | UserController, Event                   |
| Store user information (name, email, phone, profile picture)            | -                                       |
| Manage user roles (e.g., entrant, organizer)                            | -                                       |

---

## UserController

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Manage user operations such as create, update, delete                   | UserRepository                          |
| Handle user authentication and profile updates                          | UserRepository                          |

---

## UserHomeActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Main activity for users                                                 | EventController, EventAdapter           |
| Display user's events (waitlisted, selected, enrolled)                  | -                                       |
| Provide navigation to other user activities                             | UserProfileActivity, QRScanActivity     |

---

## UserProfileActivity

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Display user's profile information                                      | UserController, User                    |
| Allow user to edit their profile                                        | EditUserProfileActivity                 |

---

## UserRepository

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Handle data storage and retrieval for users                             | FirebaseFirestore, FirebaseStorage      |
| Synchronize local user data with database                               | -                                       |

---

## WaitingListAdapter

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Provide adapter to display participants in waiting lists                | User, EventParticipantsListActivity     |
| Handle actions like canceling an entrant                                | EventController                         |

---