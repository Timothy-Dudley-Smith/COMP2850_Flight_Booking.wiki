Note: Although the meeting minutes appear under one contributor on the wiki, the notes themselves were not created by a single team member. Meeting discussions, actions, and updates were regularly shared collaboratively through WhatsApp and during meetings throughout the project. One member simply uploaded and organised the final versions on the wiki for consistency and documentation purposes.

***



**19 February 12:00 PM**


Present: Mikaeel, Musaddak , Adnan , Tim

This meeting was an introduction for all of us. Adnan, Mikaeel and Musaddak met Tim for the first time. We talked about the project, what tools to use and started making user personas for the flight booking system.

_Summary_

1. Technology Stack Discussion

* We discussed what programming language and framework to use for the project.

* Tim suggested using Python. We all agreed to keep using Kotlin. We also agreed to use Gradle as the build system.




2. Persona Creation – "Mark” 

* 38-year- business executive
* He travels a lot for business two to four times per month
* He manages many bookings in different countries
* He usually books flights on his laptop or iPad while commuting, travelling or between meetings

Goals and Requirements

* He wants to book flights in under five minutes
* He wants to store his personal details for faster checkout
* He wants instant booking confirmations and clear receipts for expense claims
* He wants to manage and modify bookings quickly when plans change
* He wants access to a loyalty or rewards scheme

Pain Points / Constraints

* The booking process has too many steps
* The filtering options for direct flights and preferred airlines are poor
* Flight changes are complicated
* He has a tight schedule with little spare time
* He needs flexible tickets and approved airlines
* He is not interested in holiday bundles or extras
* He does not prioritise seat selection

The completed persona was shared and discussed with the group.





3. Persona Creation – "Jess”
Tim created another persona named Jess.

Key Characteristics of Jess
* She is a family-oriented traveller
* She is a mother with six children

We discussed:
_What her goals are when booking travel_
_What pain points she may experienc_
_What constraints affect her travel and booking experience






4. Third Persona Discussion
We discussed a third persona concept based on a "lad’s holiday" scenario.
The group noted that:
* This persona may still change
* The name and details had not been finalised yet



Actions Agreed
* Each of us was asked to create another persona before the meeting.
* Next Meeting : Tuesday, 24 February
* Time: 12:00 PM

We arranged the meeting to prepare for our meeting, with the product owner, Ban later that day.


***

***



**24 February 12:00 PM**

Present: Mikaeel, Adnan, Musaddak, Tim

We held this meeting in preperation for the upcoming meeting with the product owner, Ban, scheduled for Thursday, 26 February. We discussed any questions we had for Ban, continued developing user personas, and allocated tasks for the next stage of the project.

_Summary_

1. Preparation for Product Owner Meeting

We discussed what questions should be prepared for the meeting with Ban, Adnan suggested that the group should:
* Go through the project specification in detail
* Prepare a list of questions for Ban
* Show the personas already created
* Present draft persona ideas and sketches
* Discuss how the Git repository would be structured and managed
* Clarify  uncertainties about the project 



2. Persona Creation – “Musaddak”

Key Characteristics of Musaddak

* University student traveller
* Books group trips with friends
* Looking for cheap, fast, and practical booking options

Goals and Requirements

* Find affordable flights
* Share flight details easily with friends
* Obtain refunds if required
* Complete bookings quickly and efficiently

Pain Points / Constraints

* Limited financial budget
* Restricted to travelling during university holidays and peak periods
* Not interested in extras such as:
* Travel insurance
* Seat or class upgrades
* Sustainability-related options

The group agreed to continue refining this persona and brainstorming additional ideas in future meetings.



3. Task Allocation

The group allocated tasks for the next stage of development.

Actions Agreed:

* Each group member to create two user stories
* Michael and Mosadek to create two additional personas
* Adnan to research and begin preparing wireframe ideas for the system

***
***
26 February 12:00 PM

Present: Adnan, Mikaeel, Tim, Musaddak (online), Ban (Product Owner)

This meeting was held with the product owner, Ban, to show our current ideas, personas, and proposed features for the flight booking system to gather feedback and clarify requirements.

_Summary_

Presentation of Proposed Features

The group presented a range of proposed system features based on the previously created personas.

Features discussed included:

* * Loyalty scheme
* * Flight itineraries
* * Interactive seat maps
* * Booking multiple passengers at once
* * Instant booking confirmations and receipts
* * Fast booking workflows

The group explained how each feature linked back to specific personas and user needs.

Persona Links Discussed

Mosadek:
* Needed seat maps so he could sit with friends when travelling in a group.

Jess:
* Needed support for booking multiple passengers because she travels with a large family.

Mark:
* Needed a fast booking process with a target of under five minutes.
* Needed instant confirmations and receipts.
* Needed efficient booking management features.

Feedback from Ban
Ban advised that every feature should link back to a persona and user story. The group agreed to continue developing personas alongside the system features. She gave positive feedback on the work completed so far.


The group asked additional questions about the project requirements and expectations.

Topics discussed included:

* * Approximate number of features expected in the final system
* * Project deadlines and timelines
* * General development and logistical questions
* * Future planning and organisation of work

The meeting also involved brainstorming additional ideas that could improve the system.

* Ban suggested several additional features that could strengthen the project.

* * A loyalty and rewards scheme
* * Promo code functionality for discounts and offers

The group agreed that these would be useful additions to the final system.


***


***



10 March 12:00 PM

Present: Tim, Musaddak, Mikaeel, Adnan

This meeting mainly focused on organising the coding side of the project and making sure everyone understood their responsibilities moving into development. The group also discussed how Git would be managed throughout the project.

_Summary_

Gradle 
* Tim showed the group the Gradle setup work he had completed and how it works for the team.

This included:

* Making branches
* Pulling Git
* Fetching from other branches
* Repository management 
* Importance of regularly updating branches to reduce merge conflicts later in development.

Michael led the discussion on dividing coding responsibilities between the team members - The group agreed that the aim was to have a functional GUI completed by the end of the first week of coding.

Responsibilities were divided as follows:

Adnan

* Frontend 
* GUI design and implementation

Tim

* API development
* Airport and flight databases
* Backend integration
* SQL database

Mikaeel

* Manager/admin 
* Authentication systems
* Security features

Musaddak

Flight booking 
Passenger personal details
Booking and reservation logic

***

***


17 March 12:00 PM

Present: Adnan, Tim, Mikaeel, Musaddak

This meeting was for everyone to give an update on their assigned tasks. The group also discussed documentation, Git conflicts, backend progress, and preparation for the next meeting with Ban before the easter holidays.

Summary

GUI and Frontend Update (Adnan): 

* Adding a banner image to the homepage
* Beginning CSS styling
* Creating early page templates and layout ideas


Documentation Discussion:

Adnan raised concerns that the group was falling behind with documentation.
He encouraged the team to document more than just personas and how everyone needed evidence of development progress throughout the project.

The way they would achieve this is by:

* Archiving older versions of work
* Taking screenshots during development

Git Conflicts and Development Workflow:

Part of the meeting was spent resolving Git conflicts and fixing issues with commits and merges between backend branches.
Tim worked with Mikaeel and Musaddak on this.

Development Tools
Tim recommended using IntelliJ IDEA as the main IDE for the project. The group agreed to use IntelliJ moving forward as the standard development IDE.


Meeting with Ban:

The group agreed that another meeting with Ban would be useful before the holidays so progress could be reviewed and feedback provided.
The meeting with Ban was confirmed for Wednesday, 25 March.


Backend and Database Update:

Tim confirmed that most of the database work had been completed.
Instead of relying on external API-based databases, which could create issues due to API call limits, Tim created a static local database containing:
Flight data
Airport data
Related backend information


Mikaeel's Update:

Mikaeel explained that he had been working on:
* Encryption functionality
* Notification systems
* Security-related features
* Some systems were still incomplete and under development.

Musaddak's Update

* Seat selection logic
* Seat location handling
* Booking pricing logic


***

***


25 March 12:00 PM

Present: Adnan, Mikaeel, Musaddak, Tim, Ban (Product Owner)

This meeting was held with Ban to show the current progress of the system before the holidays. We only presented the frontend work and features completed so far, while Ban provided feedback and suggestions for future improvements.

This meeting followed up on the earlier persona and feature discussions from the February meetings.

__Summary__

The group demonstrated the state of the system and explained the work completed so far. One of the main issues discussed was the frontend layout. Ban noted that some of the flight cards were not displaying properly and advised improving the responsiveness and overall presentation of the GUI.


Feature Suggestions from Ban

Ban suggested a number of additional features that could improve the functionality of the system.

Manager Features - Ability to:
* Add and remove flights from an admin page
* Freeze or ban user accounts
* Upgrade bookings or apply discounts
* Create promo codes for groups of users
* View and visualise booking and user data

User Features - Ability to:
* View previous flights and booking history
* Change displayed currency


Ban also stressed the importance of:

* Never storing payment information as plain text
* Proper encryption and secure handling of sensitive data
* Making the website fully WCAG compliant and accessible


Git and Team Coordination

The group agreed on the importance of regularly using commands such as:
* git fetch
* git pull
* This was intended to reduce merge conflicts and ensure everyone’s branches stayed updated.


The group also discussed keeping a clearer overview of:
Outstanding tasks
Individual responsibilities
Overall development progress




***

***

**9 April 15:00 PM**

Present: Adnan, Tim, Mikaeel, Musaddaq

This meeting was called by Adnan because there were concerns that the frontend and backend were still not properly connected together. At this stage, much of the frontend was functioning visually but was not yet using the backend systems fully. The main goal of the meeting was to create a plan for integrating the frontend and backend as quickly as possible, especially with only around a month remaining before submission following the Easter break.

This meeting followed up on Ban’s earlier feedback regarding frontend improvements and system integration.

__Summary__

Frontend Progress

The frontend flow now included:
* Landing page
* Flight search pages
* Flight results pages
* Seat selection pages
* Booking process
* Booking confirmation page
* Payment


Linking Frontend and Backend:

Most of the meeting focused on discussing how the frontend and backend would be integrated together.

* Topics discussed included:
* Connecting forms to backend logic
* Linking booking information to the database
* Displaying real backend data on the frontend
* Integrating backend functionality properly into the website


The group agreed that backend integration now needed to become the main focus of the project:

The plan was:

Meet more regularly
Spend longer working sessions together during the week
Focus mainly on frontend and backend integration
Everyone agreed this was necessary to keep the project on track.



***



***





13–14 April – Intensive Integration Sessions

Present: Adnan , Mikaeel , Musaddak , Tim

Following the concerns raised during the 9 April meeting regarding frontend and backend integration, the whole team spent both 13 April and 14 April working almost continuously on the project. 

The main focus of these sessions was linking the frontend and backend systems together. By this stage, most of the frontend pages and backend functionality already existed separately, so the work mainly involved integrating the two systems properly.

Work completed during these sessions included:

Connecting frontend forms to backend
Replacing placeholder frontend data with live database data
Linking booking flows to backend booking logic
Connecting seat selection to backend seat data
Integrating account, booking, and manager functionality with the database
Testing data flow between the frontend and backend systems

The team spent most of both days coding and resolving integration issues together. By the end of these sessions, the majority of the frontend and backend linking had been completed, allowing much more of the system to function using real backend data rather than static placeholders.





***

***



23 April 10:30 PM

Present: Adnan , Tim , Mikaeel , Musaddaq

This meeting was held online and mainly focused on discussing the remaining functionality still to be implemented before submission, particularly return-flight support and backend integration updates.

Summary:

Return Flight Discussion:
* At this stage, the system only properly supported one-way flights.
* Flights could be created and managed through the system, but the booking flow itself only handled one-way journeys.
* The team discussed whether return flights would be implemented due to the limited time remaining before submission.
* After discussion, the group agreed that return-flight functionality was important enough to include in the final system.
* The team agreed to meet again on Tuesday, 28 April, to focus specifically on implementing return-flight support.



During the meeting, team members demonstrated the progress they had made on their individual areas of the system.

Tim’s Update

Tim demonstrated the manager analytics functionality he had been working on. This included analytics and reporting features for managers.

Michael’s Update

Michael demonstrated functionality allowing managers to:
* Search for users
* Lock and unlock accounts
* View user flights
* View loyalty status information

Musaddak's Update

Musaddak showed some frontend work done to the landing page (Dubai,Lounges,Refund,Entertainment Pages) & also his ticket system.

Adnan’s Update

Adnan demonstrated the updated Manage account and frontend progress completed so far.


***

***
28 April 1:00 PM
Present: Mikaeel , Musaddak , Tim , Adnan

This meeting focused mainly on implementing return-flight functionality into the booking system, following the discussions from the previous meeting. This session focused on completing the return-flight actions assigned during the 23 April meeting

Summary

Return Flight Implementation

The group worked together on attempting to implement return-flight support into the system. At this stage, the system had mainly been designed around one-way flights, so adding return-flight functionality required significant changes to both the frontend and backend booking flow.The team quickly realised that the feature was a much larger task than originally expected and would require additional development time beyond the meeting. It was agreed that Mikaeel and Musadek would take primary responsibility for completing the remaining return-flight implementation work after the session.


Documentation and Project Write-Up

While return-flight development continued, Adnan focused more heavily on meeting notes and documentation, e.g., organising evidence. 




***


***



5 May 12:00 PM

Present: Mikaeel , Musaddak , Adnan , Tim

This meeting mainly focused on finalising the remaining changes to the project before submission. The group worked on bug fixing, testing, documentation, and ensuring all features were properly integrated.

Summary
Final System Changes
The team spent most of the meeting making final improvements and corrections across the system.
Tim confirmed that the manager analytics functionality had been completed and pushed his latest work to the repository for the rest of the group.




Accessibility and WCAG Work
Adnan shared the accessibility and WCAG work that had been completed, however, due to Git-related issues, some of the changes were lost and needed to be redone.



Testing and Bug Fixing
Tim carried out UX testing and general feature testing across the system.
As issues and bugs were discovered, Tim passed them onto Mikaeel to resolve.
This included smaller frontend and backend errors found during testing and integration.


Poster Preparation
Musadek mainly focused on preparing and organising the project poster during this stage of the project.




***

***


8 May
Present: Mikaeel , Musaddak , Adnan , Tim (Teams Call)

This final meeting was held on Microsoft Teams shortly before submission.

The group carried out final checks on the project, confirmed all remaining files and documentation had been uploaded correctly, and discussed the final submission process. The meeting concluded with the team submitting the completed flight booking system project.