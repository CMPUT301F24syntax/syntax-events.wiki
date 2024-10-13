# CRC Cards

## Class: Entrant

**Responsibilities:**
- Join or leave waiting list for events
- Provide and update personal information (name, email, phone)
- Upload or remove profile picture
- Receive notifications for lottery results (win/lose)
- Accept or decline invitation to sign up for events
- View event details by scanning QR code
- Authenticate using device (instead of username/password)
- Receive geolocation warnings before joining geolocation-restricted waiting lists

**Collaborators:**
- Organizer: Receives notifications about lottery results from the organizer
- Firebase: Stores profile data and waiting list status

---

## Class: Organizer

**Responsibilities:**
- Create, manage, and publish events
- Generate and store unique promotional QR codes
- View waiting list and details of entrants
- Enable/disable geolocation restrictions for event registration
- Set participant limits for waiting lists
- Upload and update event posters
- Notify selected participants for event sign-up
- Cancel participants who did not sign up or rejected the invitation
- Draw replacement participants if needed
- View final list of all registered participants

**Collaborators:**
- Entrant: Manages waiting list and communicates selected participants
- Firebase: Stores event details and participant data
- Administrator: Works with administrators to remove events when necessary

---

## Class: Administrator

**Responsibilities:**
- Remove events that violate app policies
- Remove user profiles and images
- Remove hashed QR code data
- Browse and review all events and user profiles
- Remove facilities that violate app policy

**Collaborators:**
- Organizer: Ensures that events comply with policies
- Firebase: Accesses data to manage events and profiles
