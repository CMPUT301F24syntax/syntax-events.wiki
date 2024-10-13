## Entrant

| **Responsibilities**                                                                 | **Collaborators**               |
| ------------------------------------------------------------------------------------ | ------------------------------- |
| Join or leave waiting list for events                                                | Organizer                       |
| Provide and update personal information (name, email, phone)                         | Firebase                        |
| Upload or remove profile picture                                                     | Organizer, Firebase             |
| Receive notifications for lottery results (win/lose)                                 | Organizer                       |
| Accept or decline invitation to sign up for events                                   | Organizer                       |
| View event details by scanning QR code                                               | Organizer                       |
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
