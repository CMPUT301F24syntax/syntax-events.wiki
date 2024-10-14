# User

---

## Entrant

| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Join or leave waiting list for events                                                | Organizer                       |
| Provide and update personal information (name, email, phone)                         | Firebase                        |
| Upload or remove profile picture                                                     | Organizer, Firebase             |
| Receive notifications for lottery results (win/lose)                                 | Organizer, Notification Manager |
| Accept or decline invitation to sign up for events                                   | Organizer                       |
| View event details by scanning QR code                                               | Organizer, QR Code Manager      |
| Authenticate using device (instead of username/password)                             | Firebase                        |
| Receive geolocation warnings before joining geolocation-restricted waiting lists     | Organizer                       |

---

## Organizer

| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Create, manage, and publish events                                                   | Entrant, Firebase               |
| Generate and store unique promotional QR codes                                       | Firebase                        |
| View waiting list and details of entrants                                            | Entrant, Firebase               |
| Enable/disable geolocation restrictions for event registration                       | Firebase                        |
| Set participant limits for waiting lists                                             | Entrant                         |
| Upload and update event posters                                                      | Firebase                        |
| Notify selected participants for event sign-up                                       | Entrant                         |
| Cancel participants who did not sign up or rejected the invitation                   | Entrant                         |
| Draw replacement participants if needed                                              | Entrant                         |
| View final list of all registered participants                                       | Entrant, Firebase               |

---

## Administrator

| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Remove events that violate app policies                                              | Organizer                       |
| Remove user profiles and images                                                      | Firebase                        |
| Remove hashed QR code data                                                           | Firebase                        |
| Browse and review all events and user profiles                                       | Firebase                        |
| Remove facilities that violate app policy                                            | Organizer                       |

---

# Event

---
## Event
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Manage event details (name, description, dates, capacity)                            | Firebase                        |
| Allow entrants to join or leave the waiting list                                     | Firebase                        |
| Notify entrants of lottery results (win/lose)                                        | NotificationManager,            |
|                                                                                      | WaitingListController           |
| Generate and manage QR codes for event registration                                  | QRCodeManager                   |
| Handle event cancellations and replacements                                          | WaitingListController           |

---

## EventActivity
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Display event details and allow registration                                         | EventController,                |
|                                                                                      | WaitingListController           |
| Remove user profiles and images                                                      | Firebase                        |
| Remove hashed QR code data                                                           | Firebase                        |

---
## EventController
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Handle event creation, editing, and deletion                                         | Firebase, EventDB               |
| Manage lottery and participant notifications                                         | NotificationManager             |

---
## EventDB
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Store and retrieve event data                                                        | Firebase                        |
| Store QR codes and participant information                                           | Firebase                        |
---
# WaitingList
---
## WaitingList
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Manage the list of entrants for an event                                             | Event, Firebase                 |
| Handle entrants joining and leaving the waiting list                                 | Entrant, Event                  |
| Randomly select participants (lottery system)                                        | EventController                 |
| Notify entrants of their selection status (win/lose)                                 | NotificationManager             |
| Draw replacement participants if needed                                              | EventController                 |

---

## WaitingListController
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Handle joining and leaving the waiting list                                          | Entrant, Event                  |
| Manage the lottery system for selecting participants                                 | EventController                 |
| Handle participant cancellations and replacements                                    | EventController                 |

---

## WaitingListConnector
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Interface with Firebase to store and retrieve waiting list data                      | Firebase, EventDB               |
| Manage waiting list updates and status notifications                                 | NotificationManager             |

---
# QR Code Manager
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Generate QR codes for event registration and details                                 | EventController                 |
| Scan QR codes to retrieve event information                                          | EventController                 |
| Store and link QR code data with event details                                       | Firebase                        |

---
# Notification Manager
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Send notifications to users (lottery results, updates)                               | WaitingListController, EventController  |
| Manage notification settings for users                                               | Firebase, Entrant               |

---
# FirebaseManager
| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Handle interactions with Firebase (store, retrieve data)                               | EventController, WaitingListController    |
| Manage Firebase authentication for users                                     | UserController              |
| Interface with Firebase for storing event and user data                                    | Firebase                        |