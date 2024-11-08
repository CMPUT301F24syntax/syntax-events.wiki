# CRC (Class-Responsibility-Collaborator) Diagram

---

## Class: `UserProfileActivity`

| Responsibilities                                                                                 | Collaborators      |                                                                                                
|--------------------------------------------------------------------------------------------------|--------------------|
| - Display and manage user profile details.                                                       | - User             |
|                                                                                                  | - UserRepository   |
---

## Class: `AdminEventAdapter`

| Responsibilities                                                                                 | Collaborators         |                                                                             
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Display list of events for admin view.                                                         | - AdminEventsActivity |                        | - Provide controls for admin event actions.                                                      | - Event               |
---                                          



## Class: `OrganizerCreateEvent`

| Responsibilities                                                                                 | Collaborators     |                                                                          
|--------------------------------------------------------------------------------------------------|-------------------|
| - Facilitate creation of new events by organizers                                                | - EventRepository |
| - Facilitate creation of new events by organizers                                                | - Event           |                                
---

## Class: `WaitingListAdapter`

| Responsibilities                                                                                 | Collaborators     |                                                                           
|--------------------------------------------------------------------------------------------------|-------------------|
| - Display participants on an event’s waiting list.                                               | - Event           |                                              
|                                                                                                  | - Entrant         |                                          
---

## Class: `Entrant`

| Responsibilities                                                                                 | Collaborators     |                                                                               
|--------------------------------------------------------------------------------------------------|-------------------|                    
| - Represent a user who joins events as a participant.                                            | - User            |                             |                                                                                                  | - Event           |
---

## Class: `Notification`

| Responsibilities                                                                                 | Collaborators                |                                                                                
|--------------------------------------------------------------------------------------------------|------------------------------|
| - Store and manage notification messages.                                                        | - User                       |                                   
| - Track notification read/unread status                                                          | - NotificationCenterActivity |                                  |
---

## Class: `EventRepository`

| Responsibilities                                                                                 | Collaborators         |                                                                        
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Retrieve, add, update, and delete events in the database.                                      | - Event               |                    
| - Filter events based on user roles                                                              | - UserRepository      |
---

## Class: `EventWaitingListActivity`

| Responsibilities                                                                                 | Collaborators         |                                                                            
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Manage and display the event waiting list view                                                 | - WaitingListAdapter  |
|                                                                                                  | - Event               |
---

## Class: `MainActivity`

| Responsibilities                                                                                 | Collaborators    |                                                                               
|--------------------------------------------------------------------------------------------------|------------------|
| - Main entry point for the app, handling navigation and UI.                                      | - All Activities |                                                                                            
---

## Class: `User`

| Responsibilities                                                                                 | Collaborators    |                                                                                
|--------------------------------------------------------------------------------------------------|------------------|
| - Store and manage user details, including roles                                                 | - UserRepository |                     
|                                                                                                  | - Notification   |
---

## Class: `EventDetailActivity`

| Responsibilities                                                                                 | Collaborators  |                                                                               
|--------------------------------------------------------------------------------------------------|----------------|
| - Display detailed information for a specific event.                                             | - Event        |                                                           
---

## Class: `AdminUserDetailActivity`

| Responsibilities                                                                                 | Collaborators  |                                                                        
|--------------------------------------------------------------------------------------------------|----------------|
| - Display and manage details of a specific user for admin                                        | - User         |                                  
---

## Class: `OrganizerActivity`

| Responsibilities                                                                                 | Collaborators  |                                                                               
|--------------------------------------------------------------------------------------------------|----------------|
| - Main screen for organizers, providing event management tools                                   | - Event        |
---

## Class: `UserHomeActivity`

| Responsibilities                                                                                 | Collaborators         |                                                                          
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Main screen for users, displaying user-related events and notifications                        | - NotificationAdapter |                            
|                                                                                                  | - EventAdapter        |                                              
---

## Class: `Event`

| Responsibilities                                                                                 | Collaborators         |                                                                         
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Store event details like title, date, location.                                                | - EventRepository     |                                                 
| - Track participants and waiting list.                                                           | - User                |
---

## Class: `AdminUserAdapter`

| Responsibilities                                                                                 | Collaborators         |                                                                         
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Adapter for displaying user details in admin view.                                             | - AdminUsersActivity   |
---

## Class: `FacilityProfileActivity`

| Responsibilities                                                                                 | Collaborators         |                                                                        
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Display and edit facility details                                                              | - Facility            |                           
---

## Class: `Facility`

| Responsibilities                                                                                 | Collaborators             |                                                                      
|--------------------------------------------------------------------------------------------------|---------------------------|
| - Represent facility details.                                                                    | - FacilityProfileActivity |                        
---

## Class: `NotificationAdapter`

| Responsibilities                                                                                 | Collaborators                |                                                                               
|--------------------------------------------------------------------------------------------------|------------------------------|
| - Adapter to display notifications in list format.                                               | - NotificationCenterActivity |
---

## Class: `AdminEventsActivity`

| Responsibilities                                                                                 | Collaborators             |                                                                    
|--------------------------------------------------------------------------------------------------|---------------------------|
| - Display and manage events from an admin perspective                                            | - AdminEventAdapterevents |                                    
---

## Class: `EditUserProfileActivity`

| Responsibilities                                                                                 | Collaborators |                                                                                
|--------------------------------------------------------------------------------------------------|---------------|
| - Facilitate editing of user profile details                                                     | - User        |
---

## Class: `AdminEventDetailActivity`

| Responsibilities                                                                                 | Collaborators |                                                                                                                                                                         
|--------------------------------------------------------------------------------------------------|---------------|
| - Display detailed information for events to admins                                              | - Event       |
---

## Class: `AdminUsersActivity`

| Responsibilities                                                                                 | Collaborators      |                                                                           
|--------------------------------------------------------------------------------------------------|--------------------|
| - Display list of users for admins to manage                                                     | - AdminUserAdapter |
---

## Class: `EventAdapter`

| Responsibilities                                                                                 | Collaborators      |                                                                            
|--------------------------------------------------------------------------------------------------|--------------------|
| - Adapter to display events in list format for users                                             | - UserHomeActivity |                             
---

## Class: `NotificationCenterActivity`

| Responsibilities                                                                                 | Collaborators         |                                                                        
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Main notification center, displaying all notifications for users.                              | - NotificationAdapter |                          
---

## Class: `UserRepository`

| Responsibilities                                                                                 | Collaborators |                                                                                
|--------------------------------------------------------------------------------------------------|---------------|
| - Retrieve, add, and update user data in the database                                            | - User        |                                 
---

## Class: `AdminActivity`

| Responsibilities                                                                                 | Collaborators         |                                                                        
|--------------------------------------------------------------------------------------------------|-----------------------|
| - Main screen for admin, displaying admin options and data                                       | - AdminEventsActivity |                                      
---

## Class: `EditEventActivity`

| Responsibilities                                                                                 | Collaborators |                                                                                
|--------------------------------------------------------------------------------------------------|---------------|
| - Allow users to edit event details                                                              | - Event.      |                                       
---

## Class: `CreateUserProfileActivity`

| Responsibilities                                                                                 | Collaborators    |                                                                            
|--------------------------------------------------------------------------------------------------|------------------|
| - Facilitates the creation of a new user profile.                                                | - UserRepository |                                                    
