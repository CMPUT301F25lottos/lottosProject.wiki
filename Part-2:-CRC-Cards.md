Object Oriented Analysis of the Project

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-78e5fc21-7fff-c31c-1a90-c57e5d19204e"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Wait List</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Keeping track of who, how many people, whether they were selected successfully in different events | Events, Lottery System
Entrants are able to join/ leave the waiting list before and after being selected |  
Selecting a replacement participant when the selected participant decides not to attend the event | Events, Lottery System

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b8204fde-7fff-da8d-b6c8-862181b3e349"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Invite Notification</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Notify User whether they got selected from the event they register or not | Lottery System, Device
Can be declined or accepted | Wait List

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c6454ee2-7fff-efd1-9ac3-95495ac2d2fa"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Events</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Contain the information about the events (event descriptions, event poster, promotional QR code, geological requirement) | Wait List, Entrant, Organizer, QR Code
Certain amount of entrant are able to sign up through the event detail | Entrant, Wait List
Showing the maximum number of people who can join events and the number of people on the waitlist | Entrant, Wait List

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1d1f9493-7fff-05c4-233e-11862c479225"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">User Information</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Used to Identify the entrant (name, email phone number) | Entrant, Organizer, Administer
Have a history of event that the entrant had registered | Wait List

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-e4daa61a-7fff-170d-cd1f-0e29940a4e78"><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Lottery System</span></h3><div dir="ltr" style="margin-left:0pt;" align="left">
Responsibilities | Collaborators
-- | --
Randomly select certain amount of entrants from the wait list that can be participating in the event | Entrant, Wait List, Invite Notification

</div></b>