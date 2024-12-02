# CRC (Class-Responsibility-Collaborator) Diagram

---

## User

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| View available events                                          | EventController              |
| Join or leave waiting lists for events                         | EventController              |
| Receive notifications about events                             | NotificationController       |
| Accept or decline event invitations                            | EventController              |
| Update personal profile information                            | UserController               |
| Upload or remove profile picture                               | UserController               |
| Scan QR codes to view event details                            | QRCodeController             |
| Provide location for location-restricted events                | UserController, EventController |

---

## UserController

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Add, update, and delete users                                  | UserRepository               |
| Validate user data                                             | UserRepository               |
| Update user location                                           | UserRepository               |
| Get user by device ID                                          | UserRepository               |
| Manage user profile data                                       | UserRepository               |

---

## UserRepository

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Fetch and update user data from Firestore                      | FirebaseFirestore            |
| Upload user profile images to Firebase Storage                 | FirebaseStorage              |
| Update user location in Firestore                              | FirebaseFirestore            |
| Convert user data to and from HashMaps                         | UserController               |

---

## Event

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Store and manage event details                                 | EventController              |
| Manage participant lists (waiting, selected, confirmed, canceled) | EventController           |
| Store event images (poster, QR code)                           | EventController              |
| Provide event data for display                                 | EventController              |

---

## EventController

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Add, update, and delete events                                 | EventRepository, UserController |
| Manage participant lists                                       | EventRepository, UserController |
| Perform event draws and redraws                                | EventRepository, NotificationController |
| Send notifications to participants                             | NotificationController, UserController |
| Fetch participant locations                                    | UserController, MapActivity    |
| Handle QR code scanning for events                             | QRCodeController               |

---

## EventRepository

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Fetch and update event data from Firestore                     | FirebaseFirestore            |
| Upload event images (poster, QR code) to Firebase Storage      | FirebaseStorage              |
| Convert event data to and from HashMaps                        | EventController              |

---

## Facility

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Store facility details (name, location, organizer ID)          | UserController, User         |
| Provide facility information for events                        | EventController              |

---

## Notification

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Represent notification data                                    | NotificationController       |
| Generate unique notification IDs                               | NotificationController       |

---

## NotificationController

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Fetch unread notifications for users                           | FirebaseFirestore            |
| Mark notifications as read                                     | FirebaseFirestore            |
| Send notifications to users                                    | NotificationRepository, NotificationUtils |

---

## NotificationRepository

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Add notifications to Firestore                                 | FirebaseFirestore            |
| Retrieve notifications                                         | FirebaseFirestore            |

---

## NotificationUtils

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Create notification channels                                   | Android NotificationManager  |
| Send system notifications                                      | Android NotificationManager  |

---

## QRCodeController

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Handle QR code scanning                                        | QRScanActivity               |
| Process scanned QR codes to extract event IDs                  | EventController              |

---

## QRScanActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Initiate QR code scanning process                              | QRCodeController             |
| Handle QR code scan results                                    | QRCodeController, EventController |

---

## MapActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display participant locations on a map                         | EventController              |
| Utilize Google Maps API for map functionalities                | Google Maps API              |

---

## MainActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Initialize application components                              | UserController               |
| Handle user authentication via device ID                       | UserController               |
| Navigate to appropriate activities based on user role          | UserHomeActivity, AdminActivity |

---

## UserHomeActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display user's events (waitlisted, selected, enrolled)         | EventController              |
| Provide access to user profile and organizer functionalities   | UserProfileActivity, OrganizerActivity |
| Handle notification listening and display                      | NotificationController       |

---

## UserProfileActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display user's profile information                             | UserController               |
| Navigate to edit profile                                       | EditUserProfileActivity      |

---

## EditUserProfileActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Allow user to edit profile details                             | UserController               |
| Validate and save updated profile information                  | UserController               |

---

## OrganizerActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display organizer's events                                     | EventController              |
| Provide options to create new events                           | OrganizerCreateEvent         |
| Manage facility profile                                        | FacilityProfileActivity      |

---

## OrganizerCreateEvent

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Collect event details from organizer                           | EventController              |
| Validate and create new events                                 | EventController, UserController |

---

## FacilityProfileActivity

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Collect and update facility details                            | UserController               |
| Associate facility with organizer                              | UserController               |

---

## WaitingListAdapter

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display participant lists in RecyclerView                      | EventParticipantsListActivity |
| Handle cancel entrant action                                   | EventController              |

---

## EventAdapter

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Display event lists in RecyclerView                            | UserHomeActivity, OrganizerActivity |
| Handle event item clicks                                       | EventDetailActivity          |

---

## DataCallback\<T\>

| **Responsibilities**                                           | **Collaborators**            |
| -------------------------------------------------------------- | ---------------------------- |
| Provide a callback interface for asynchronous data operations  | Various Controllers and Repositories |

---