**Backend Architecture Overview**

This section contains the backend planning, database design, and system diagrams used throughout development of the flight booking system.

**Backend Design & Architecture**

**User Account Model**

Relevant files: User.kt, UserTable.kt


**Purpose**
The user model represents registered accounts in our flight booking system. It supports authentication, account status, and some personalisation such as stored seat preferences for future implementation.


**Key Fields**

* userId: uniquely identifies each user
* email: is unique and used as the login identifier
* passwordHash, salt: support secure password storage
* role: separates normal users from managers
* status: tracks whether an account is active, frozen, or deleted
* seatPreference: supports a feature where users can select preferred seats
* failedLoginAttempts, accountLocked, lockedAt: support account lockout behaviour


**Design Justification**

Rationale Behind Design

There are more fields than those strictly required for login because the system aims to behave like a realistic flight booking platform.
Security fields improve login safety role enables manager-only functionality (e.g. promo codes, customer communication)

The following methods are included as extension points for future development:

* updateDetails()
* updatePassword()
* setSeatPreference()

These allow account-related behaviour to remain within the model rather than being spread across services.


**Diagram**


<img width="257" height="638" alt="User" src="https://github.com/user-attachments/assets/2754a514-98c3-4660-bdee-a5f2c400b2a1" />








**AuthenticationService**

Relevant files: AuthenticationService.kt

**Purpose**

The AuthenticationService provides user authentication functionality. This includes registering users/managers, logging in users, handling sessions, verifying one-time passwords (OTP), and resetting passwords.
It serves as the primary link between user input and account data stored in the database.

**Key Responsibilities:**

Register users and managers
Authenticate login credentials using password hashing
Track failed login attempts and lock accounts
Create and manage sessions
Support OTP-based authentication
Enable password resets
Retrieve user data


**Design Justification**

Security operations are isolated in the AuthenticationService, improving maintainability and avoiding duplication in route handlers.

It depends on:

* User for account data
* EncryptionService for hashing and verification
* LoyaltyService for account creation during registration
* Security Design

**Security Design**

The system includes:

* Salted password hashing
* Failed login tracking
* Temporary account lockout
* OTP verification
* Session expiration after inactivity

**Connection to Personas**

The design for authentication and security was mainly based on information received from Priya and Mikaeel.
Priya’s ideas affected one-time-password authentication, lockout of accounts, and password security.
The ideas of Mikaeel affected role-based permissions and account management features.

**Diagram**


<img width="242" height="348" alt="AuthenticationService" src="https://github.com/user-attachments/assets/cc19f870-2c5d-4e98-a3d6-90addf4d1304" />






**EncryptionService**

Relevant files: EncryptionService.kt

**Purpose**

EncryptionService handles password security. It generates salts, hashes passwords, and verifies credentials during authentication.

**Key Responsibilities:**

* Generate salts
* Hash passwords
* Verify passwords


**Design Justification**

Password handling is separated to ensure consistency and avoid duplicated logic.
The service is used by AuthenticationService during registration and login.

**Security Design**

* Passwords are salted before hashing
* Salts are generated using SecureRandom
* SHA-256 is used for hashing
* Only hashes are stored

This prevents storing plain-text passwords and reduces vulnerability to rainbow table attacks.

**Design Trade-Offs**

SHA-256
* Simple and suitable for this project
* In production, stronger algorithms would be preferred

Custom salting
* More transparent implementation
* Slightly more complex than library-based approaches


Diagram



<img width="365" height="243" alt="EncryptionService" src="https://github.com/user-attachments/assets/f0e356ac-20e7-4e4d-83d1-b999006301c1" />






**Payment & PaymentService**

**Purpose**

The Payment class and PaymentService handle payment processing within the system. They simulate realistic payment flows, including validation, processing, and refunds.

**Key Responsibilities**

Payment

* Represents a payment transaction
* Stores payment details (amount, booking ID, status)
* Tracks lifecycle (pending, success, failed, refunded)

PaymentService

* Validates card details
* Simulates payment processing
* Updates payment status
* Handles refunds
* Retrieves payments by booking or user

Design Justification

Separating payment logic improves isolation of financial operations.

* Payment → data representation
* PaymentService → processing logic

Validation is performed before processing to avoid unnecessary computation.

**Payment Flow**

1. User enters card details
2. Validation is performed:
* card number
* Luhn algorithm
* expiry date
* CVV
3. Payment created with PENDING status
4. Processing is simulated
5. Status updated to:
* SUCCESS
* FAILED
6. Result returned to CheckoutService

**Security & Validation**

* 16-digit card number required
* Luhn algorithm verification
* Valid expiry date
* CVV (3–4 digits)
* Non-empty cardholder name
Only the last four digits are stored.

**Diagram**

<img width="262" height="416" alt="Payment" src="https://github.com/user-attachments/assets/2fcee737-f693-455b-ad79-d8e7b1a26591" />
<img width="312" height="281" alt="PaymentService" src="https://github.com/user-attachments/assets/8b2aeab4-431b-4502-bb4a-cd6453b6ea98" />















**CheckoutService**

Relevant files: CheckoutService.kt

**Purpose**

The CheckoutService manages the complete booking workflow. It integrates multiple services to finalise a booking.

**Responsibilities**

* Validate seat holds
* Apply loyalty points
* Apply promo codes
* Process payments
* Confirm bookings
* Generate PDF tickets
* Send confirmation emails
* Update loyalty points

**Design Justification**

The booking process involves multiple systems. A central service simplifies coordination.
This approach:
* centralises booking logic
* keeps services independent
* improves maintainability

**System Integration**

Uses:
* PriceHoldService
* PaymentService
* LoyaltyService
* PromoCodeService
* TicketPdfService
* EmailService

**Checkout Flow**

1. Validate hold
2. Check expiry
3. Apply loyalty points
4. Apply promo codes
5. Calculate final price
6. Process payment
7. On success:
* confirm booking
* update loyalty points
* record promo usage
8. Generate PDF ticket
9. Send email confirmation
10. Return result

* Fast booking → business users
* Seat security → family users
* Confirmation → all users
* Cost reduction → budget users

**Design Trade-Offs**

* Centralised workflow increases complexity
* Synchronous processing reduces scalability
* Email failure does not block booking

**Connection to Personas**

The process of checkout was based on some project personas.
* Mark had an influence on making the process fast and efficient.
* Jess affected the creation of a temporary seat hold system to avoid separated family seating.
* Daniel had an influence on rapid booking confirmation and minimal checkout problems.
* Rachel had an impact on loyalty points and discounts management.

**Diagram**


<img width="367" height="272" alt="CheckoutService" src="https://github.com/user-attachments/assets/9e3b6e98-294a-4699-9e5a-785efc73e758" />

























**EmailService & TicketPdfService**

Relevant files: EmailService.kt, TicketPdfService.kt

**Purpose**

These services handle booking confirmation and communication.
* TicketPdfService generates PDF tickets
* EmailService sends confirmation emails

**Key Responsibilities**

TicketPdfService
* Generate PDF tickets
* Include:
* * passenger name
* * booking reference
* * route
* * date/time
* * seats
* * total
* Return ByteArray

EmailService
* Send booking emails
* Attach PDF tickets
* Send general emails
* Configure SMTP

**Key Attributes**

EmailService
* smtpHost: String
* smtpPort: String
* smtpUsername: String
* smtpPassword: String
* fromEmail: String

TicketPdfService
* Stateless (no attributes)

**Design Justification**

Separates document generation from communication.

Benefits:
* reusable services
* cleaner checkout logic
* easier testing

**Workflow**
1. Booking confirmed
2. PDF generated
3. PDF returned as ByteArray
4. Email sent
5. Ticket attached

**Design Trade-Offs**

* Manual PDF generation → more control, more complexity
* Stateless design → simple but requires regeneration
* SMTP → simple but not scalable

**Diagram**

<img width="297" height="401" alt="EmailService" src="https://github.com/user-attachments/assets/e2af7d15-c3e7-420a-afe0-ac28ea05ee84" />
<img width="496" height="237" alt="TicketPdfService" src="https://github.com/user-attachments/assets/1c6a0f38-ed5b-4dba-8c5c-7d0ba2a9ea00" />



























**Booking Service**

Relevant Files: Booking.kt, BookingSeat.kt, BookingSeats.kt

**Purpose**

The booking service is responsible for managing bookings within the system. It is responsible for creating, updating and storing the details of bookings. The booking service handles features like linking selected seats to a booking, changing the availability status of seats, retrieving booking details and allowing bookings to be cancelled.

The service represents the point where a user’s selected flight and seats become a permanent booking record in the database.

**Key Responsibilities**

* Create bookings for users after seat selection
* Validate that selected seats exist before booking
* Check that the seats are available
* Link booked seats through the BookingSeats table
* Mark booked seats as unavailable
* Cancel bookings and release seats back to availability
* Retrieve booking details by bookingId or userId
* Update seats for an existing booking
* Return booking summaries with flight details for display

**Design Justification**

The booking service separates confirmed booking logic from temporary seat selection and hold logic. This improves reliability because seats are only permanently assigned once a booking is created.

The use of a separate BookingSeats table allows a booking to contain multiple seats without storing seat numbers in a single field. This is useful for group bookings because each passenger may require a different seat.

Seat availability is updated inside database transactions, which helps keep bookings and seat data consistent.

**Design Tradeoffs**

* The service requires multiple database operations for each booking.
* Seat availability must be carefully updated to prevent conflicts.
* Using a join table adds complexity but improves flexibility.
* Some pricing values are currently simplified and could be expanded further.

**Connection to Personas**

* Jess’s contribution was in promoting multi-passenger bookings and group seat allocation.
* Rebecca contributed to the booking management capabilities and quick access to booking information.
* Daniel contributed to easy booking confirmation in emergencies.

**Diagram**


<img width="251" height="150" alt="Bookings" src="https://github.com/user-attachments/assets/3f9af053-adf5-44db-ab66-95cb7f76e573" />


















**Passenger Service**

Relevant files: PassengerService.kt, Passenger.kt

**Purpose**

The passenger service manages passenger information linked to confirmed bookings. It stores passenger details such as name, title, gender, date of birth and passport number.

This allows a booking to contain one or more passengers, which supports both individual and group flight bookings.

**Key Responsibilities**

* Add one or more passengers to an existing booking.
* Validate that the booking exists before adding passengers.
* Store passenger identity and passport details.
* Retrieve all passengers linked to a booking.
* Update passenger details.
* Delete passengers linked to a booking.

**Design Justification**

Passenger data is separated from booking data because a single booking may contain multiple passengers. This avoids duplicating booking information and makes the system more flexible.

Before passengers are inserted, the service checks that the booking exists. This prevents orphan passenger records from being created without a valid booking.

The PassengerInput model helps separate incoming form data from the final Passenger database object.

**Design Tradeoffs**

* Passenger records depend on bookings being created first.
* More joins may be needed when displaying full booking information.
* Sensitive passport data must be handled carefully.
* Validation could be expanded further in future versions.

**Connection to Personas**

* Jess influenced support for multiple passengers linked to a single booking.
* James influenced the need for clearer passenger data handling and accessible form structures.

**Diagram**


<img width="287" height="275" alt="Passengers" src="https://github.com/user-attachments/assets/666bfa44-ec8c-4039-a1f0-a0e4ff08fda9" />


















**Price Hold Service**

Relevant Files: PriceHoldService.kt, PriceHold.kt

**Purpose**

The price hold service manages temporary holds for selected seats before payment is completed. It prevents selected seats from being taken by another user while the current user continues through checkout.

This service acts as the transition stage between seat selection and confirmed booking.

**Key Responsibilities**

* Create temporary holds for selected seats.
* Validate that selected seats still exist.
* Check selected seats are available.
* Calculate total hold price based on flight price and seat class.
* Apply seat class multipliers for economy, premium economy and business.
* Support return flight price calculation.
* Store held seats in the PriceHoldSeats table.
* Mark held seats as unavailable.
* Expire holds and release seats.
* Retrieve hold details.
* Convert valid holds into confirmed bookings.

**Design Justification**

Temporary holds are important because users may take time to complete payment. Without a hold system, 2 users could attempt to book the same seat at the same time.

The PriceHoldSeats table separates the hold itself from the seats linked to it. This supports bookings with multiple passengers and keeps the database structure cleaner.

The hold expiry system helps prevent seats from being locked forever if a user abandons checkout.

Seat class multipliers make the price calculation more realistic by allowing Business and Premium Economy seats to cost more than Economy seats.


**Return Flight Support**

The service includes support for optional return flight holds. When return flight data is provided, return seats are validated and included in the total price calculation.

This allows the checkout process to handle both one-way and return bookings while still using the same hold-based workflow.

**Design Tradeoffs**

* Temporary holds require expiry handling.
* More database operations are needed during checkout.
* Return flight handling increases complexity.
* If a hold expires, seats must be released correctly to avoid blocking future bookings.

**Connection to Personas**

* Daniel impacted temporary seat holding in order to minimize the chances of losing the seats when booking at short notice.
* Liam impacted temporary price holding while considering travel choices.
* Jess impacted seat holding for families.

**Diagram**




<img width="257" height="223" alt="PriceHolds" src="https://github.com/user-attachments/assets/12c51899-10f9-4372-98fe-56afe5b00838" />







**Loyalty Service**

Relevant files: LoyaltyService.kt, LoyaltyAccount.kt

**Purpose**

The loyalty service manages loyalty accounts and loyalty point balances for users. It allows users to earn points from bookings and redeem points to reduce the final checkout price.

This adds a reward system to the platform and encourages repeat use.

**Key Responsibilities**

* Create loyalty accounts for users.
* Prevent duplicate loyalty accounts.
* Retrieve loyalty account details.
* Add earned points after successful bookings.
* Redeem points during checkout.
* Validate that users have enough points before redemption.
* Calculate discounts from redeemed points.

**Design Justification**

Loyalty logic is separated into its own service so that point calculation and balance updates are not mixed into bookings or payment code.

The service distinguishes between calculating a discount and redeeming points. This is useful because the system can preview a discount before permanently changing the user’s points balance.

The loyalty account is stored separately from the user model, which keeps authentication data and reward data independent.

**Design Tradeoffs**

* Checkout depends on the loyalty service when points are used.
* Point redemption requires validation to prevent negative balances.
* The current discount calculation is simple and could be adjusted in the future.
* Additional database updates are required after successful payment.

**Connection to Personas**

* Rachel impacted loyalty point and reward management features.
* Mark impacted the development of programs for repeat travelers.

**Diagram**



<img width="275" height="141" alt="LoyaltyAccounts" src="https://github.com/user-attachments/assets/37ead456-a766-4ce0-9b03-40a3660b88ea" />
































**Support Ticket Service**

Relevant files: TicketService.kt, SupportTicket.kt, TicketDTOs.kt

**Purpose**

The ticket service manages customer support tickets. It allows users to create support requests and allows managers to update ticket status, add notes, archive tickets and notify customers by email.

This provides a structured way for users to raise issues about bookings or request changes.

**Key Responsibilities**

* Create new support tickets.
* Store customer name, email, bookingId, request type, and message.
* Set new tickets to OPEN status.
* Retrieve all support tickets for management.
* Update ticket status and manager notes.
* Track ticket history when changes occur.
* Send email updates when tickets are resolved or rejected.
* Archive support tickets.
* Support booking change requests through seat update logic.

**Booking Change Integration**

For Tickets with the request type CHANGE_BOOKING, the service can update booking seats when the manager resolves the ticket.

The manager note is checked to see if it contains valid seat numbers, such as 4A or 5B. If the format is valid, the service calls BookingService to update the booking’s seats.

This connects customer support directly to booking management while keeping the actual booking update logic inside BookingService.


**Design Justification**

Support tickets are separated from bookings because not every support request directly changes a booking. Some tickets may be general queries, while others may involve refunds, changes, or other customer issues.

Ticket history is stored separately so that status changes and manager notes can be tracked over time. This improves traceability and makes the system more realistic.

Email notification is included so users receive updates when their tickets are resolved or rejected.

**Design Tradeoffs**

* Support ticket updates depend on email delivery.
* Booking change requests require careful validation of manager notes.
* Using manager notes to trigger seat changes is simple but could be replaced with a more structured form later.
* Ticket history improves traceability but adds extra database complexity.

**Connection to Personas**

* Margaret influenced simplification of ticket workflow processes and better customer communication.
* Rachel influenced fast account-support and handling of loyalty issues.
* Mikaeel influenced the management ticket handling and booking adjustment process.

* Diagram

<img width="338" height="317" alt="SupportTickets" src="https://github.com/user-attachments/assets/1ddb7422-6e55-47d3-8316-18238bd96224" />




**Manager Analytics Service**

Relevant files: Booking.kt, Flight.kt, SupportTicket.kt

**Purpose**

Provides the functions required for the manager analysis service. This is so that the manager can easily see a number of statistics on historic bookings and flights. It allows for the display of a graph detailing the most popular booking times which could allow for advertisements targeted at specific times. Most popular and complete route popularity ordering to show any under booked routes with potential for removal. Or any routes that are constantly booked out and can benefit from more frequent flights.

**Calculates and returns**

* total bookings
* upcoming flights
* No. Of open tickets
* Most popular route (Route with most bookings per Hour)
* popular routes (Routes sorted by no. bookings)
* bookings per route
* bookings per flight

**Key Responsibilities**

* calculate key metrics on the performance of different routes
* list any support tasks awaiting resolution
* show the amount of bookings made at each hour of the day
* associate flights with their routes and increment the bookings per route by bookings per flight for every flight
* provide a clean ManagerAnalyticsResponse for the API

**Design Justification**

The manager analytics service is kept separate from other features because it is a reporting feature rather than a database transaction feature. This keep dashboard calculations separate.

This service combines data from lots of different tables into a clean single response to send to the API which makes the frontend much simpler.

Given the data we have access to through the bookings and flights, these metrics seemed as though the best for the manager to have quick access to. It highlights Tim conscious tasks such as support tickets and updates as customer booking patterns change.

The booking per hour graph was best represented in a graph format rather than a list due so the manager can see at a glance clusters of high booking activity.

**Design Tradeoffs**

* Given time constraints we weren’t able to implement more advanced filtering options and more graphs such as ones detailing revenue, and most profitable routes.
* There is also no option to filter by airport or data.

**Diagram**



<img width="450" height="458" alt="ManagerAnalytics" src="https://github.com/user-attachments/assets/f96ec63d-0632-48a0-9f9d-3699b10f7c3f" />













**Sequence/Flow Diagram**

**Purpose**

This section includes both a UML sequence diagram and a booking flow/activity diagram to show how the checkout process moves between services during booking confirmation.

This sequence diagram describes all the steps taken during checkout up to the point where the user gets a confirmation e-mail with a PDF ticket.

The checkout process is controlled by CheckoutService, which takes care of payment handling, seat hold validation and conversion, loyalty points calculation, application of a promo code, and sending of the confirmation email.

**Checkout Process Flow**

1. User initiates checkout
2. CheckoutService validates the existing seat hold
3. Loyalty points are calculated, if selected
4. Promo code is validated, if available
5. PaymentService handles the payment
6. If payment failed, then booking is not confirmed
7. In case of successful payment:
* * Seat hold is turned into a booking
* * Loyalty points are applied
* * Promo code usage is logged
* * PDF ticket is created
* * Confirmation e-mail is sent


**Diagram**

<img width="811" height="371" alt="Sequence Diagram" src="https://github.com/user-attachments/assets/06003a2c-ee1b-4082-b240-33a717f42ba0" />
<img width="287" height="740" alt="Flow" src="https://github.com/user-attachments/assets/32eab2a9-80b9-43b7-8d74-47c418ab1cd6" />



**Design Explanation**

As the checkout process utilizes several services, CheckoutService is responsible for orchestrating this process.

Responsibilities of each service are separated clearly:
* PriceHoldService provides temporary seat reservations
* PaymentService validates and completes payment
* LoyaltyService deals with loyalty points
* PromoCodeService applies discounts
* TicketPdfService creates PDF tickets
* EmailService sends emails

**Failure Handling**

The sequence diagram has both successful and unsuccessful payment sequences.

In case of an unsuccessful payment:
* the booking will not be confirmed
* there will be no ticket generation
* there will be no confirmation mail

In case of a successful payment:
* the booking will be confirmed
* the user will receive the PDF ticket in their mail

**Connection to Personas**

* Mark inspired the development of instant booking confirmations and download tickets.
* Graham inspired the design of clear confirmation emails that do not require logging in again.
* Alex inspired accurate travel communication and booking documents accessible during travel.


**Database Design**

**Introduction**

The design of the database revolved around the core processes involved in the flight booking platform:
* flight search
* seat selection
* reservation of seats temporarily
* confirmation of bookings
* payment processing
* loyalty points and promotion codes
* helpdesk and communication between customers and managers

This project makes use of the H2 database with the Exposed ORM library. The tables are created at run time using SchemaUtils.create(...)

To make the design diagram clearer, the database is broken down into three parts:
1. Core Flight & Booking Database
2. Checkout, Payments & Rewards Database
3. Helpdesk & Communication Database

**Why Are There Separate Diagrams for This Database?**

In reality, there are multiple tables in the database. Therefore, trying to include all of them in one diagram will make it complicated and hard to understand.

Therefore, the database has been divided into the following categories based on the workflow:
* Core Flight and Booking Database: includes flights, seats, passengers, and bookings.
* Checkout, Payments, and Loyalty Database: includes holds, payments, loyalty and promotions.
* Support and Management Communications Database: includes support tickets and management emails.

<img width="701" height="966" alt="Database Diagram 1" src="https://github.com/user-attachments/assets/69355f91-3800-4b42-a3c3-89e9c4183556" />



**Diagram 1: Core Flight & Booking Database**

**Purpose**

The following diagram represents the primary data schema which would be used to search flights, select seats, store information about passengers, and make bookings.

**Design Explanation**

Booking-related data is represented using several separate tables, where each table plays its role:
* Flights holds information about the route, date, time, duration, and price of each flight
* Airports holds information about airports and references flights via departure/arrival codes
* Seats holds individual seats for each flight
* Bookings holds information about each confirmed booking
* BookingSeats connects each booking to the seats chosen for it
* Passengers holds data about passengers who booked the tickets
* Layovers enables the software to deal with non-direct flights

**Design Justification**

Database design uses data normalisation to ensure that all repeated data is eliminated.

Table BookingSeats is needed due to the possibility of booking multiple seats for one trip; therefore, this is required to handle more real-life scenarios, such as family trips.

Passenger information is stored in a separate table because one booking may have several passengers; therefore, there is no need to duplicate booking-level information for each passenger.

Layover table is needed to enable dealing with multi-stop trips without complicating the Flights table.

**Relationship Summary**

* A single user may book several tickets
* Each ticket may include several travelers
* Each ticket may include several seats
* Each flight may include several seats and tickets
* An airport is used for several flights

**Design Advantages**

* Distinct division of duties among tables
* Reflects real-life booking situations (several travelers and seats per ticket)
* Scalable design allowing further additions (return flights, first-class service)

**Transition to Checkout System**

Whereas Diagram 1 illustrates the fundamental components for creating a booking system, the system also needs a unique flow of events when it comes to checkout.

The process of booking a flight cannot be performed in one move. It involves:
* choosing seats
* making reservations on them
* paying for their cost
* offering discounts

Therefore, extra tables are added to the database.

Diagram 2 illustrates this.



<img width="1053" height="746" alt="Database Diagram 2" src="https://github.com/user-attachments/assets/2146ae56-483b-49d6-ac89-e8fa27cfd9f7" />









**Diagram 2: Checkout, Payments, and Loyalty Database**

**General Considerations on Database Design and Trade-offs**

**Separate Holds and Bookings**

Holds are kept apart from bookings that have been paid.
Reason:
This avoids permanent seat booking without payment.
Trade-off:
More tables and logic regarding holds expiration. But ensures proper bookings.

**Join Tables for Seat Selection**

BookingSeats and PriceHoldSeats join tables to associate booking or hold with seat selection.
Reason:
Multiple seats can be selected by a single booking or hold.
Trade-off:
A more complicated solution but much more flexible.

**Separate Payments from Bookings**

Payments data is separated into its own table instead of having inside the booking table.
Reason:
Payment status may change regardless of booking status.
Trade-off:
Complex coordination in checkout process.

**Separate Promo and Loyalty Data**

Loyalty rewards points data and promo code usage is kept separate.
Reason:
Independent tracking and management of both.
Trade-off:
Need several database queries at checkout stage.

**Support History Tracking**

Updates of support tickets are tracked in history table.
Reason:
Previous modifications and history preservation.
Trade-off:
Additional database updates required.

**Use of H2 Database**

Reason:
Easily available and convenient for course tasks.
Trade-off:
Not recommended for production environment.






























**Moving On to Support and Manager Systems**

Besides being able to make bookings and check them out, there should be other features that will provide customer services and communication as well.
Once the booking has been made, users may wish to:
* make modifications (e.g., change seats)
* raise concerns
* inquire about the booking
For this purpose, the system provides a different set of tables for support tickets, ticket history, and manager-to-customer communication.
This feature is illustrated in Diagram 3.


<img width="711" height="962" alt="Database Diagram 3" src="https://github.com/user-attachments/assets/35fa7a21-b197-4534-a76f-7aa0926e64e4" />


**Diagram 3: Manager Support & Communication Database**

**Purpose**

The below diagram demonstrates the database design of the customer support and manager-to-customer communication.
It facilitates:
* creating customer support tickets
* reviewing and responding to customer tickets
* managing ticket statuses
* keeping records of ticket history
* saving records of emails between managers and customers

**Design Explanation**

The support system is independent from the main booking tables, as the information on customer service is not necessary for the booking tables.
* SupportTickets stores the current status of a customer support ticket.
* SupportTicketHistory stores past changes in ticket status.
* ManagerSentEmails stores emails sent from managers to their customers.
* Bookings allows for linking customer support tickets to bookings.
* Users allows for linking manager messages with actual manager accounts.

**Design Justification**

Customer support tickets are connected to bookings since the most problems arise from the booked trips, for example, changing seats, helping with anything, or checking details of the booking.

Separating SupportTicketHistory from SupportTickets is essential as tickets could have changed status more than once. 

The ManagerSentEmails table is kept separate to enable the separation of manager communication from the ticketing system.

It facilitates a more realistic model of the airline since customer support and communication form an integral part of the process rather than additional features.


**Conclusion**

In general, the design of the backend involved breaking down various responsibilities among separate services to keep it easier to maintain as the project progressed.

Many decisions in terms of the final architecture were made based on the personas as well as the feedback provided by the product owner, in relation to the issues related to security, fast booking, loyalty points, accessibility, seat holding, customer support, etc.

The final architecture tried to make the whole system as realistic as possible without overwhelming the project.

