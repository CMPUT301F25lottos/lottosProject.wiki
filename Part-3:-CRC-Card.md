<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-3958519a-7fff-a233-7ddd-c335f5dea1d7"><br /><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">CreateEventScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow the organizer to create a new event, | Event, organizer
Validate inputs and save the event data to Firestore | database

</div><br /></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e0a959bb-7fff-42bc-b3da-ffe007c5fe5f"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">EditProfileScreen&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display current user profile informationAllow user to edit name, email, and phone number (not username) | Profile, organizer/ entrant
Allow user to delete their profile |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c22d6953-7fff-5151-0c4b-609a4d112223"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">EntrantEventsScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display a list of open and closed events | Events, CreateEventScreen
Allow entrants to join or leave open eventsRestrict actions on closed events | entrant, waitlist

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-82b2ef8c-7fff-8c7e-b4e3-749b91c9a75a"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">EventDetailsScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display detailed event information (name, description, date, location, capacity, etc.) | Event, CreateEventScreen
Allow entrant to join the waitlist or view current status | Entrant, waitlist

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e5746aec-7fff-ac00-c7ca-9b11a9cc81c3"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">EventHistoryScreen&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Show a history of events the entrant has registered for, whether they were selected or not. | Lottery system, Event

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-6fa10178-7fff-ba39-f945-ba5a3ef118f5"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">HomeScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
A navigation page that direct user to all different pages |  

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e293e7b4-7fff-ccca-756d-01db1d8a9a66"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">LoginScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Authenticate user by checking entered credentials against the database | User, database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-0e0aec0e-7fff-dde0-6406-f84a7f4e3f50"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">LotteryInfoScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
informed the user about the criteria or guidelines for the lottery selection process | Lottery system

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-bb9036e2-7fff-ee5a-30f6-8ee4ce2aeaed"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">LotterySystem&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Randomly select certain amount of entrants from the wait list that can be participating in the event | Waitlist
Update and notify each entrant’s event status (selected/uninvited) | NotificationScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c2cfc601-7fff-03c7-62c5-a7c48ee3a428"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">NotificationScreen&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display notifications received by the user (as entrant) | Entrant
Display notifications sent by the user (as organizer) | SendNotificationScreen
Message stored in database | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-fea532ad-7fff-15dc-86b2-a85246efe290"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ProfileScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display the user’s profile information (name, username, email, phone) | Entrant / Organizer

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-8dd19175-7fff-271b-0843-59d07c57fff6"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">SendNotificationScreen&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Allow organizer to select an event and a target group (waitlist, selected, or cancelled entrants) | Event, organizer,
Compose a message and send it to selected users | NotificationScreen
Store messages in database (notification) | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f4498481-7fff-3cb5-fb06-6372c7056597"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">SignupScreen&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Create a profile with username, name, email and phone number, | Entrant / Organizer
Create profile entry in Firestore | database

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-dcfe8a61-7fff-4bb6-502c-706c449506c1"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">WelcomeScreen</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Display welcome message and app introduction | N/A
Offer navigation to LoginScreen or SignupScreen | LoginScreen, SignupScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ff1fdef3-7fff-5ba0-c8c4-73648f8917d2"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Event&nbsp;&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage event data (name, date, time, description, capacities, organizer info) | Organizer / Entrant,  CreateEventScreen, EventDetailsScreen
Maintain lists of entrants (selected, waitlisted, cancelled). | Database, EventHistoryScreen
Provide status updates for entrants (e.g., open, closed, filled). | Entrants, EntrantEventsScreen
Coordinate with the LotterySystem to randomly select entrants. | LotterySystem

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-13a7227f-7fff-6dfb-2747-c82a9e6cd2bb"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Entrant&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represent a user participating in events | Event
Join or leave waitlists | WaitList, EntrantEventsScreen
Receive notifications and lottery outcomes | NotificationScreen

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-73f440ca-7fff-7f69-6568-5db8b9488d2d"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Organizer&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represent a user creating and managing events | N/A
Edit events | CreateEventScreen
Communicate with entrants through notifications | SendNotificationScreen,

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f51a0619-7fff-92c6-0365-55eecfa210fe"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">WaitList&nbsp;&nbsp;&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Manage entrants waiting for selection into events |  
Track entrants’ order and status | entrant
Interface with LotterySystem for random selection | LotterySystem

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-8ba68cd0-7fff-a28b-1346-9877c6cb7e4b"><p dir="ltr" style="line-height:1.38;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:12pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Notification</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Represent a single notification message between users. | Event, Organizer, Entrant, NotificationScreen, SendNotificationScreen

</div></b>

