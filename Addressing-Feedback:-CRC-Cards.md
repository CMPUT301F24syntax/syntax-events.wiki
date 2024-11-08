# CRC (Class-Responsibility-Collaborator) Diagram

---

## User

### <span style="color:red">Entrant</span>

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Participate in events (accept/decline invitations)                      | Organizer, ParticipantManager          |
| Join or leave waiting lists                                             | Organizer, EventParticipationManager    |
| Receive geolocation warnings before joining restricted waiting lists    | Organizer, NotificationManager         |
| Join the waiting list for a specific event                              | WaitingListManager, EventController    |
| Leave the waiting list for a specific event                             | WaitingListManager, EventController    |
| Provide personal information (name, email, phone)                       | ProfileManager, FirebaseManager        |
| Update personal information on profile                                  | ProfileManager, FirebaseManager        |
| Upload a profile picture                                                | ProfileManager, FirebaseManager        |
| Remove profile picture                                                  | ProfileManager, FirebaseManager        |
| Generate profile picture deterministically if not uploaded             | ProfileManager                          |
| Receive notifications when chosen or not chosen from the waiting list  | NotificationSender, Entrant            |
| Opt out of receiving notifications from organizers and admin           | NotificationSettingsManager, Entrant    |
| Accept invitation to register/sign up for an event                      | ParticipantManager, EventController    |
| Decline invitation to register/sign up for an event                     | ParticipantManager, EventController    |
| View event details by scanning QR code                                  | QRCodeManager, EventController         |
| Sign up for an event by scanning QR code                                | QRCodeManager, EventController         |
| Be identified by device without using username and password             | AuthenticationManager, FirebaseManager |
| Receive geolocation warnings before joining restricted waiting lists    | NotificationManager, Entrant           |

---

## Entrant

| **Responsibilities**                                                    | **Collaborators**         |
| ----------------------------------------------------------------------- | ------------------------- |
| Join or Leave Event Waitlist                                            | User                      |
| Opt out of receiving notifications from organizers and admin            | UserHomeActivity          |
| Accept invitation to register/sign up for an event                      | UserProfileActivity       |
| Decline invitation to register/sign up for an event                     | UserRepository            |
| View event details by scanning QR code                                  | Event                     |
| Sign up for an event by scanning QR code                                | NotificationCenterActivity|
| Receive geolocation warnings before joining restricted waiting lists    |                           |
| Generate profile picture deterministically if not uploaded              |                           |
---

### Organizer

| **Responsibilities**                                                    | **Collaborators**                                              |
| ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| Manage event lifecycle (create, publish, update, delete)                | User

---

## Event Management

### Organizer

| **Responsibilities**                                                    | **Collaborators**                                              |
| ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| Manage event lifecycle (create, publish, update, delete)                | EventManagementController, ParticipantManager, NotificationManager |

### EventManagementController

| **Responsibilities**                                                    | **Collaborators**         |
| ----------------------------------------------------------------------- | ------------------------- |
| Create, manage, and publish events                                      | EventDB, FirebaseManager  |
| Enable/disable geolocation restrictions for event registration          | EventDB, FirebaseManager  |
| Set participant limits for waiting lists                                | EventDB, FirebaseManager  |

### ParticipantManager

| **Responsibilities**                                                    | **Collaborators**                      |
| ----------------------------------------------------------------------- | -------------------------------------- |
| Notify selected participants for event sign-up                          | Entrant, NotificationSender            |
| Cancel participants who did not sign up or rejected the invitation      | Entrant                                |
| Draw replacement participants if needed                                 | Entrant, EventController               |
| View final list of all registered participants                         | Entrant, FirebaseManager               |
| Provide another chance to be chosen if a selected user declines        | WaitingListManager, LotteryManager     |
| Handle participant acceptances and declines                            | Entrant, EventController               |

---

## Event Operations

### Event

| **Responsibilities**                                                    | **Collaborators**                            |
| ----------------------------------------------------------------------- | -------------------------------------------- |
| Manage core event details (name, description, dates, capacity)          | FirebaseManager, EventDetailsManager         |

### EventRegistrationManager

| **Responsibilities**                                                    | **Collaborators**                       |
| ----------------------------------------------------------------------- | --------------------------------------- |
| Allow entrants to join or leave the waiting list                        | WaitingListController, EventController  |
| Handle event cancellations and replacements                             | WaitingListController, EventController  |

### EventNotificationManager

| **Responsibilities**                                                    | **Collaborators**             |
| ----------------------------------------------------------------------- | ----------------------------- |
| Notify entrants of lottery results (win/lose)                          | NotificationSender, Entrant   |
| Send event-related notifications                                        | NotificationSender, Entrant   |

### EventActivity

| **Responsibilities**                                                    | **Collaborators**                               |
| ----------------------------------------------------------------------- | ----------------------------------------------- |
| Display event details                                                   | EventController, WaitingListController          |
| Manage event registrations                                              | EventController, WaitingListController          |
| Remove user profiles and images                                         | FirebaseManager                                 |
| Remove hashed QR code data                                              | FirebaseManager                                 |
| Handle event creation, editing, and deletion                           | FirebaseManager, EventDB, ParticipantManager    |
| Coordinate with EventDB for data operations                            | FirebaseManager, EventDB                        |

### EventDB

| **Responsibilities**                                                    | **Collaborators**                            |
| ----------------------------------------------------------------------- | -------------------------------------------- |
| Store and retrieve event data                                           | FirebaseManager, EventController, QRCodeManager |
| Store QR codes and participant information                              | FirebaseManager                               |

---

## Waiting List Management

### WaitingList

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Manage the list of entrants for an event                                | Event, WaitingListController    |
| Handle entrants joining and leaving the waiting list                    | Entrant, Event                  |

### LotteryManager

| **Responsibilities**                                                    | **Collaborators**                        |
| ----------------------------------------------------------------------- | ---------------------------------------- |
| Manage the lottery system for selecting participants                    | EventController, WaitingListConnector    |
| Sample a specified number of attendees to register for the event        | EventController, WaitingListConnector    |
| Handle participant cancellations and replacements                      | EventController, WaitingListConnector    |

### WaitingListNotificationManager

| **Responsibilities**                                                    | **Collaborators**           |
| ----------------------------------------------------------------------- | --------------------------- |
| Notify entrants of their selection status (win/lose)                    | NotificationSender, Entrant |

### WaitingListController

| **Responsibilities**                                                    | **Collaborators**   |
| ----------------------------------------------------------------------- | ------------------- |
| Handle entrants joining and leaving the waiting list                    | Entrant, WaitingList |

### WaitingListConnector

| **Responsibilities**                                                    | **Collaborators**           |
| ----------------------------------------------------------------------- | --------------------------- |
| Interface with Firebase to store and retrieve waiting list data         | FirebaseManager, EventDB     |
| Manage waiting list updates and status notifications                    | NotificationSender           |

---

## System Management

### QRCodeManager

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Generate QR codes for event registration and details                    | EventController                 |
| Scan QR codes to retrieve event information                             | EventController                 |
| Store and link QR code data with event details                          | FirebaseManager                 |

### NotificationManager

| **Responsibilities**                                                    | **Collaborators**                           |
| ----------------------------------------------------------------------- | ------------------------------------------- |
| Send notifications to users (lottery results, updates)                  | WaitingListController, EventController      |
| Manage notification settings for users                                 | FirebaseManager, Entrant                    |

### NotificationSender

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Send notifications to users (lottery results, updates)                  | NotificationManager             |

### NotificationSettingsManager

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Manage user notification preferences                                   | NotificationManager             |

### FirebaseManager

| **Responsibilities**                                                    | **Collaborators**                             |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| Handle interactions with Firebase (store, retrieve data)                | EventController, WaitingListController, UserController |
| Manage Firebase authentication for users                                | UserController                                |
| Interface with Firebase for storing event and user data                 | EventController, WaitingListController, UserController |

---

## Administrator

| **Responsibilities**                                                    | **Collaborators**                             |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| Remove events                                                           | EventDB, FirebaseManager                      |
| Remove profiles                                                         | UserController, FirebaseManager               |
| Remove images                                                           | ImageManager, FirebaseManager                 |
| Remove hashed QR code data                                              | FirebaseManager                               |
| Browse events                                                           | EventDB, FirebaseManager                      |
| Browse profiles                                                         | UserController, FirebaseManager               |
| Browse images                                                           | ImageManager, FirebaseManager                 |
| Remove facilities that violate app policy                              | FirebaseManager, ImageManager                 |

---

## ImageManager

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Handle uploading, storing, and deleting images (event posters, profile pictures) | FirebaseManager, Organizer, Administrator |

---

## UserController

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Manage user profiles                                                    | FirebaseManager                 |
| Remove user profiles as needed                                          | FirebaseManager, Administrator  |

---

## SecurityManager

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Handle data encryption and security protocols                          | AuthenticationManager, FirebaseManager |
| Manage permissions and access control                                  | AuthenticationManager, FirebaseManager |

---

## ErrorManager

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Capture and handle application errors                                  | All classes                     |
| Log errors for debugging and monitoring                                | All classes                     |

---