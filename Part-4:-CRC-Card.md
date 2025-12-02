<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-6b034b84-7fff-58d5-7377-aa798bd221be"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Account</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EditProfileScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display current user profile informationAllow user to edit name, email, and phone number (not username) | Firebase

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ec23667c-7fff-a846-ac42-e9dd1da80c66"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; ProfileScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display user’s information such as: username, name, email, phone number | UserProfileManager
Switch to Admin mode | Admin
Allow user to delete its profile | firebase
Direct user to EditProfileScreen | EditProfileScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-687a05ed-7fff-bf79-b730-f253ce7c27b2"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserProfileManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage the function in ProfileScreen and EditProfileScreen (load, update, delete) | ProfileScreen, EditProfileScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-15c951e8-7fff-cd02-9f85-f4d1f1005d17"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Admin</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; AlllmagesAdapter</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage the functions in AlllmageScreen | AlllmageScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5f3f64be-7fff-e908-01df-48f7a28af8ea"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; AlllmageScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display all the event image stored in the firebase | firebase
Delete the event image |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4bd25092-7fff-fbf1-8732-67665db65525"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventimageData</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Data model that stores the event’s ID, poster image URL, name, and organizer name for displaying event images in the admin interface | AlllmageScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-cc3c49f3-7fff-176b-6e28-6cc99e852665"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; FullScreenImageDialog</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Displays an event poster image using a provided image URL and allows the user to close it. | event,

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ccfbf25c-7fff-28a6-49af-d43171c96887"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserAdapter</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
displays user accounts with their joined/created event counts and provides a delete callback for each user item. | ViewUserScreen, user

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b9e3cd01-7fff-3ab0-14f0-04dea375f183"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Userltem</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
data model that stores a user’s ID along with the number of events they have joined and created |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-faf598cc-7fff-4adc-e510-f1829a9d95a7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; ViewUsersScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Admin-only fragment that lists all users from Firebase, shows how many events they’ve joined/created, and lets the admin delete users | Firebase, event, admin

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9878f1b1-7fff-5b0c-6fa3-e26fee999db4"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Auth</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; LoginScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Authenticate user by checking entered credentials against the database | User, Firebase

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b7ebee1c-7fff-6c14-8604-0769da6a37ae"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; SignupScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Create a profile with username, name, email and phone number, | Entrant / Organizer

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d831f803-7fff-7c83-c8e3-6ebc4d482fbc"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserAuthenticator</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Authenticates users using Firestore username/password login and registration. | Firebase, SignupScreen, LoginScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-97614b1d-7fff-a7f7-0ce3-0590e12d1dbc"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserSession</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Provides simple session checks, allowing the app to know if a user is logged in. | user

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0f5e6910-7fff-baac-bacf-b13e8ee1f054"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Entities</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Entrant</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage event data (name, date, time, description, capacities, organizer info) | Organizer / Entrant,  CreateEventScreen, EventDetailsScreen
Maintain lists of entrants (selected, waitlisted, cancelled). | Database, EventHistoryScreen
Provide status updates for entrants (e.g., open, closed, filled). | Entrants, EntrantEventsScreen
Coordinate with the LotterySystem to randomly select entrants. | LotterySystem

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-63c6d74e-7fff-d01a-0f14-e9014b2f8214"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Event</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage event data (name, date, time, description, capacities, organizer info) | Organizer / Entrant,  CreateEventScreen, EventDetailsScreen
Maintain lists of entrants (selected, waitlisted, cancelled). | Database, EventHistoryScreen
Provide status updates for entrants (e.g., open, closed, filled). | Entrants, EntrantEventsScreen
Coordinate with the LotterySystem to randomly select entrants. | LotterySystem

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7fa635b3-7fff-e13a-39f3-a1a89e56fc2e"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Eventinfo</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Stores core event details, including its description, location, and selection capacity. | events

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-19bbceb2-7fff-f162-89bf-a5c09c69b78d"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventList</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Provides methods to add and remove events, allowing the list to be updated easily. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-83cb6e91-7fff-027e-c165-19c5b3a0e201"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">- Eventtime</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Stores an event’s full schedule, including start/end dates, times, and the days of the week it runs. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0183b619-7fff-12a4-6b1f-187e0d08dc1d"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Organizer</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represent a user creating and managing events | N/A
Edit events | CreateEventScreen
Communicate with entrants through notifications | SendNotificationScreen,

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-48a97486-7fff-2b55-912e-0de53e200991"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; User</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represents an app user, storing their username, personal details, and all event-related lists. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c02a9360-7fff-4f62-ed86-55623bf71c59"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Userinfo</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Stores a user’s personal details, including display name, email, password, and phone number. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9b5cc266-7fff-64b2-3123-78834c2eee3b"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserList</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Provides simple methods to add and remove users from the list. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0fcb33df-7fff-7ac4-dc1a-a8a371fcaddb"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; WaitList</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage entrants waiting for selection into events |  
Track entrants’ order and status | entrant
Interface with LotterySystem for random selection | LotterySystem

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-24ece8bd-7fff-9349-cd06-71c8d37e8850"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Events</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EntrantEventManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Loads event data from Firestore into simple EventModel objects for entrant and admin views (open events and event history). | Firebase, EventHistoryScreen, HomeScreen
Provides filtering logic to narrow events by keyword tags and by the user’s availability time range. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ef314273-7fff-a54c-434a-de44b72f4bf1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventDetailsManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manages entrant actions, such as joining/leaving the waitlist and accepting or declining invitations using Firestore transactions. | Firebase, Lottery System
Admin can delete an event | admin
Loads event details and user state for the EventDetailsScreen (including waitlist users). | EventDetailsScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-a0e640fd-7fff-b460-d504-f4b90b57d751"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventDetailsScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display detailed event information (name, description, date, location, capacity, etc.) | Event, CreateEventScreen
Handles user actions, such as joining/leaving the waitlist, accepting/declining invitations, and navigating to related screens. | Entrant, waitlist, invitations

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-35a4ad27-7fff-c83f-0ea7-19b75ce6671e"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventHistoryScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Show a history of events the entrant has registered for, whether they were selected or not. | Lottery system, Event

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7af9e39d-7fff-eba4-bdd1-51132fd8be20"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Home</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventStatusUpdater</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Checks all events’ register end times and determines whether each event should still be open. | Events,

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-dd98c2ed-7fff-fe28-9c0a-d1587fa9224a"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; HomeScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
A navigation page that direct user to all different pages |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-638707e3-7fff-139c-a4ff-8917a7b7b561"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; UserStatusUpdater</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Acts as the main landing screen, deciding if the user is an admin or regular entrant and showing the appropriate event list. | Admin, user, events,
Keeps event data fresh, updating IsOpen statuses, sweeping expired selections, then loading events from Firestore via EntrantEventManager. | EventStatusUpdater

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7cad6442-7fff-3144-28ea-429616c0a0e1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Lottery</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; LotteryInfoScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
informed the user about the criteria or guidelines for the lottery selection process | Lottery system

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b5b2fb07-7fff-4111-e4ad-bb150c747450"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; LotterySystem</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Randomly select certain amount of entrants from the wait list that can be participating in the event | Waitlist
Update and notify each entrant’s event status (selected/uninvited) | NotificationScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d0e97edb-7fff-52a8-ba3d-dfc6533dca13"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Notifications</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; NotificationAdapter</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Displays a list of notifications, binding event name, message, sender, receiver, and timestamp. | NotificationScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e4a247a9-7fff-5ed7-8c39-3d16f79e9230"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; Notificationitem</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represents a single notification, storing its ID, message content, related event name, sender, and receiver. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-7f68b1b5-7fff-7af4-a222-3c228280826a"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; NotificationManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Loads notifications from Firestore, either all notifications for admins or only those received by a specific user. | NotificationScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-3f04dd90-7fff-90bf-cebe-530b212323fb"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; NotificationScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display notifications sent by the user (as organizer) | SendNotificationScreen
Message stored in database | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-895d22f0-7fff-a581-2a0e-870c3693eb1e"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; SendNotificationScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow organizer to select an event and a target group (waitlist, selected, or cancelled entrants)/ | Event, organizer,
Compose a message and send it to selected users | NotificationScreen
Store messages in database (notification) | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-d0bfa59f-7fff-b3bc-f818-6d2787409f12"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Organizer</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; CreateEventScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow the organizer to create a new event, | Event, organizer
Validate inputs and save the event data to Firestore | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-cf7ceead-7fff-c988-7dec-ae747a3878e8"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; DateTimePickerHelper</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Provides a reusable helper that shows a combined date-then-time picker dialog for event scheduling. | CreateEventScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-28e993ec-7fff-de43-d371-58d6cf144077"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EditEventScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow the organizer to update the event, including uploading a new poster, modifying details, validating inputs, and saving all changes back to Firestore. | Organizer, event

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c81d680b-7fff-f37f-1556-17fa4e2a68a4"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; OrganizerEventDetailsManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Loads full event data for organizers, including all participant lists: waitlist, selected, not selected, enrolled, and cancelled users. | OrganizerEventDetailsScreen
Runs the lottery for a waitlisted event, randomly selecting users up to selectionCap, moving the rest into a “not selected” list, and clearing the waitlist while updating each user’s Firestore event lists. | Firebase,
Sends batch notifications via Firestore, informing selected users they’ve been chosen and not selected users that they weren’t, all inside a single WriteBatch commit. | Notifications, firebase

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1174f2a6-7fff-08a6-5a0a-c58a3fe31a81"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; OrganizerEventDetailsScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Loads and displays full organizer-facing event details, including basic info plus counts and lists for waitlisted, selected, not selected, enrolled, and cancelled users. | event
Controls the “Run Lottery” button, only showing it to the organizer when registration is closed, the lottery hasn’t run yet, and there are users on the waitlist. | Lottery, organizer

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0ab11f21-7fff-21f2-af28-2cbbf9ce12a7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; OrganizerEventManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Creates new events in Firestore, saving all core details (times, location, caps, organizer info, poster URL, filter keywords) and initializing all participant lists (waitlist, selected, enrolled, cancelled, etc.). | Firestore, event

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-bef38147-7fff-306d-894a-9930d5b65155"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; OrganizerEventsScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Lets the organizer select an event from the list, then either edit it or view detailed participant lists using the “Edit Event” and “View Event Details” buttons. | OrganizerEventManager

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9793a9d2-7fff-4a08-b463-c0ef8852bcde"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Others</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventListAdapter</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Handles selection and navigation, highlighting the selected item | Event

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-393c3b19-7fff-595f-9662-43a94615f8ec"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; EventRepository</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Get, create, update, and delete event documents from the firebase | events

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-62a3d34a-7fff-6f2e-d72a-6b12167d1398"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; ImageLoader</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Loads images from a URL on a background thread using a fixed-thread executor, preventing UI blocking or lag. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5d726978-7fff-7d58-9c8f-76d457290edc"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; TimeUtils</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Converts Firebase Timestamp or Date objects into Java Date, making event times easy to work with. |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4199291d-7fff-8f0b-f28a-6fb4ee9d49bc"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">-&nbsp; WelcomeScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display welcome message and app introduction | N/A
Offer navigation to LoginScreen or SignupScreen | LoginScreen, SignupScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ee4c2bff-7fff-9d18-15f4-2590ee688f03"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Firebase</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Store user/ event/ notification/ device details |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-518a8199-7fff-63ab-8ad1-a638a52ca6bc"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CsvExportManager</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Extracts a specific user list (e.g., enrolled users) from event data and formats that data into CSV text. | Firebase

</div></b>