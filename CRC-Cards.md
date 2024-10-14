# User

---

### <span style="color:red">Entrant</span>

| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Participate in events (accept/decline invitations)                      | Organizer, ParticipantManager   |
| Join or leave waiting lists                                             | Organizer, EventParticipationManager |
| Receive geolocation warnings before joining restricted waiting lists    | Organizer, Notification Manager |

### Profile Manager
| **Responsibilities**                                                    | **Collaborators**   |
| ----------------------------------------------------------------------- | ------------------- |
| Provide and update personal information (name, email, phone)            | FirebaseManager     |
| Upload or remove profile picture                                        | FirebaseManager     |

### AuthenticationManager
| **Responsibilities**                                                    | **Collaborators** |
| ----------------------------------------------------------------------- | ------------------- |
| Authenticate using device (instead of username/password)                | FirebaseManager     |

---
# Event

---

## Event Management

### Organizer
| **Responsibilities**                                                    | **Collaborators**                       |
| ----------------------------------------------------------------------- | --------------------------------------- |
| Manage event lifecycle (create, publish, update, delete)                | EventManagementController, ParticipantManager, Notification Manager |

### EventManagementController
| **Responsibilities**                                                    | **Collaborators**   |
| ----------------------------------------------------------------------- | ------------------- |
| Create, manage, and publish events                                      | EventDB, FirebaseManager       |
| Enable/disable geolocation restrictions for event registration          | EventDB, FirebaseManager       |
| Set participant limits for waiting lists                                | EventDB, FirebaseManager       |

### ParticipantManager
| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Notify selected participants for event sign-up                          | Entrant, Notification Manager   |
| Cancel participants who did not sign up or rejected the invitation      | Entrant                         |
| Draw replacement participants if needed                                 | Entrant, EventController        |
| View final list of all registered participants                         | Entrant, FirebaseManager        |

---

## Event Operations
--- 
### Event
| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Manage core event details (name, description, dates, capacity)          | FirebaseManager, EventDetailsManager |

### EventRegistrationManager
| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Allow entrants to join or leave the waiting list                        | WaitingListController, EventController |
| Handle event cancellations and replacements                             | WaitingListController, EventController |

### EventNotificationManager
| **Responsibilities**                                                    | **Collaborators**             |
| ----------------------------------------------------------------------- | ----------------------------- |
| Notify entrants of lottery results (win/lose)                          | Notification Manager, Entrant |
| Send event-related notifications                                        | Notification Manager, Entrant |

### EventActivity
| **Responsibilities**                                                    | **Collaborators**                     |
| ----------------------------------------------------------------------- | ------------------------------------- |
| Display event details                                                   | EventController, WaitingListController |
| Manage event registrations                                              | EventController, WaitingListController |
| Remove user profiles and images                                         | FirebaseManager                       |
| Remove hashed QR code data                                              | FirebaseManager                       |

### EventActivity
| **Responsibilities**                                                    | **Collaborators**                             |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| Handle event creation, editing, and deletion                           | FirebaseManager, EventDB, ParticipantManager  |
| Coordinate with EventDB for data operations                            | FirebaseManager, EventDB                      |

### EventDB
| **Responsibilities**                                                    | **Collaborators**                             |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| Store and retrieve event data                                           | FirebaseManager, EventController, QRCodeManager |
| Store QR codes and participant information                              | FirebaseManager                               |

---

## Waiting List Management

---

### WaitingList
| **Responsibilities**                                                    | **Collaborators**             |
| ----------------------------------------------------------------------- | ----------------------------- |
| Manage the list of entrants for an event                                | Event, WaitingListController  |
| Handle entrants joining and leaving the waiting list                    | Entrant, Event                |

### LotteryManager
| **Responsibilities**                                                    | **Collaborators**                   |
| ----------------------------------------------------------------------- | ----------------------------------- |
| Manage the lottery system for selecting participants                    | EventController, WaitingListConnector |
| Handle participant cancellations and replacements                      | EventController, WaitingListConnector |

### WaitingListNotificationManager
| **Responsibilities**                                                    | **Collaborators**           |
| ----------------------------------------------------------------------- | --------------------------- |
| Notify entrants of their selection status (win/lose)                    | Notification Manager, Entrant |

### WaitingListController
| **Responsibilities**                                                    | **Collaborators**   |
| ----------------------------------------------------------------------- | ------------------- |
| Handle entrants joining and leaving the waiting list                    | Entrant, WaitingList |

### WaitingListConnector
| **Responsibilities**                                                    | **Collaborators**           |
| ----------------------------------------------------------------------- | --------------------------- |
| Interface with Firebase to store and retrieve waiting list data         | FirebaseManager, EventDB     |
| Manage waiting list updates and status notifications                    | Notification Manager         |
---

## System Management

--- 

### QRCodeManager
| **Responsibilities**                                                    | **Collaborators**               |
| ----------------------------------------------------------------------- | ------------------------------- |
| Generate QR codes for event registration and details                    | EventController                 |
| Scan QR codes to retrieve event information                             | EventController                 |
| Store and link QR code data with event details                          | FirebaseManager                 |


### Notification Manager
| **Responsibilities**                                                    | **Collaborators**                           |
| ----------------------------------------------------------------------- | ------------------------------------------- |
| Send notifications to users (lottery results, updates)                  | WaitingListController, EventController      |
| Manage notification settings for users                                 | FirebaseManager, Entrant                    |

### FirebaseManager
| **Responsibilities**                                                    | **Collaborators**                             |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| Handle interactions with Firebase (store, retrieve data)                | EventController, WaitingListController, UserController |
| Manage Firebase authentication for users                                | UserController                                |
| Interface with Firebase for storing event and user data                 | EventController, WaitingListController, UserController |
--- 
