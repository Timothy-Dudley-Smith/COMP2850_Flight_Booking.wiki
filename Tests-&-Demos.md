# Flight Booking E2E Testing

This document tests and demonstrates end-to-end examples of every criterion in the flight booking specification and our user story scenarios.

## Booking System

Users can search for a flight using departure and destination airports, travel dates, and the number of passengers. They can then select flights, enter passenger details, and proceed with payment. As an optional enhancement, seat selection is included during booking. Reservation cancellation and modification are handled through the support ticket tool shown later.

This is demonstrated in the following scenarios:

1. `1.1 Guest User, 1 passenger` - [Booking_System_1_1_Demo.mp4](https://drive.google.com/file/d/1sMCRkRydazCSK4QDyJUsSUSVbeqvAZk4/view?usp=sharing)
2. `1.2 Guest User, 3 passengers` - [Booking_System_1_2_Demo.mp4](https://drive.google.com/file/d/1KOZVHo_HBiVwMAui6goPgp1wn4qpkMrA/view?usp=sharing)
3. `1.3 Logged in User, 2 People` - [Booking_System_1_3_Demo.mp4](https://drive.google.com/file/d/1FZLlzKIWWw0U174o8A0qMhVvwRklLNtm/view?usp=sharing)
4. `1.4 Proof of bookings actually being created` - [Booking_System_1_4_Demo.mp4](https://drive.google.com/file/d/1B_QSEuCgwaUwzr63NQvtJcAU1USf38ka/view?usp=sharing)
5. `1.5 Example of the accounts used for those bookings` - [Booking_System_1_5_Demo.mp4](https://drive.google.com/file/d/1vDBUvw87o8uWUDOS-bpnJ7behKDtU32B/view?usp=sharing)

During the creation of these demos, we noticed a few errors, such as select-flight buttons not working correctly for return flights. Only the outbound-flight selection allowed the user to continue (`1.1`, `1:06`). A further demo of this correction will be included at the end.

## Management System

The airline manager has access to a management portal where they can track all reservations made via the system, view upcoming flight availability, and access reports containing details such as the most popular routes and peak booking times.

These are demonstrated in the following:

1. `2.1 Manager Login with 2FA` - [Management_System_2_1.mp4](https://drive.google.com/file/d/1wb8kPVVyftT9H4UkQnaf6l2zyqXdApxr/view?usp=sharing)
2. `2.2 Non-manager users cannot access the operations console` - [Management_System_2_2.mp4](https://drive.google.com/file/d/1gp3xTWH-wj7iO03gGH4EsNlM2pJjEDkT/view?usp=sharing)
3. `2.3 Manager view and edit all bookings` - [Management_System_2_3.mp4](https://drive.google.com/file/d/1JYJiWcN1cCCdX7Y2qz0NEuOLMrovldkj/view?usp=sharing)
4. `2.4 Manager flight view, including upcoming availability and the ability to add and remove flights and airports` - [Management_System_2_4.mp4](https://drive.google.com/file/d/1LSpayIuuVG-poDJZiA0CUZdRDjK0v1aA/view?usp=sharing)
5. `2.5 Analytics page` - [Management_System_2_5.mp4](https://drive.google.com/file/d/1rOYDGcLV3xWwpuhA_AzYI9Zp_ztbYoWD/view?usp=sharing)

In these tests, we noticed inconsistent styling and a missing header on both Flight View and Edit Bookings. These will be corrected and re-demonstrated. Flight View also does not yet support removing airports.

## User Interaction System

Users can request modifications to bookings, including changing details and making cancellations, by creating a support ticket that is then responded to by a manager. The same system is also used to submit complaints. Users are notified of responses by email.

1. `3.1 Demo of the support system` - [User_interaction_System_3_1.mp4](https://drive.google.com/file/d/1ywdOsZhVhD1kLXgL44vZWhu2VmEAZJEm/view?usp=sharing)

## User Story Satisfaction

### 1. One-time passcode login
As a security-conscious customer, I can get a one-time code emailed to me when I sign in so that even if my password leaks, no one can get into my account without my inbox too.

This user wanted increased security, so we implemented a one-time passcode feature that is required for all logins to the system.

Demo: [Story_1.mp4](https://drive.google.com/file/d/1pdeiJnql0UgzqQyGeIYwQLvdyV1QPBAL/view?usp=sharing)

### 2. Guest booking lookup
As an infrequent customer, I can pull up my booking with just a reference and my surname so that I do not have to make an account for a trip I am taking once a year.

This user wants the ability to view their bookings without creating an account.

Demo: [Story_2.mp4](https://drive.google.com/file/d/1m2LUIwYn90OqWE0lG2kehArde3f9NFXh/view?usp=sharing)

We noticed here that the user cannot see the name associated with their booking on the confirmation email. They would have to contact management if they made a mistake with their last name during booking creation.

### 3. Search flights by date
As a business traveller, I can search for flights between two airports on a date that suits me so that I am not wading through results that have nothing to do with where I am going.

This user wants to be able to search for flights by date.

Demo: [Story_3.mp4](https://drive.google.com/file/d/1Sn7fQC41P7WqLJzhxX8s3ZSmPrV2eSN7/view?usp=sharing)

We noticed here that the date of the flight is not visible on the card that shows the flight info and class selections.

### 4. View seat availability
As a planner, I can see which seats are still available before I commit so that I am not halfway through checkout when I find out the flight is full.

This user wants to be able to see a seat map during booking that shows available and unavailable seats.

Demo: [Story_4___Seatmap.mp4](https://drive.google.com/file/d/1SGNXgAQ5xbDOglee46s7OWAfY18bbROX/view?usp=sharing)

### 5. Select seats together for multiple passengers
As a parent planning a family trip, I can pick seats together for everyone on the booking so that we are not scattered around the cabin with kids on their own.

This user wants to be able to select seats for multiple passengers in the same booking.

Demo: [Story_5.mp4](https://drive.google.com/file/d/1X0fiUn5RuxzUAeMYFhm7eZJYsZJb5zL3/view?usp=sharing)

### 6. Hold seats during payment
As someone booking a last-minute flight, I can have my seats held while I pay so that the flight does not disappear halfway through checkout.

This user wants to ensure that no one can take their seat while they complete payment.

Demo: [Demo_6_Hold.mp4](https://drive.google.com/file/d/17SKlLzymMjj_7fqnemUZ668cO_HpFzbo/view?usp=sharing)

I forgot to mention in the video that the hold is removed if the booking is not completed in a small amount of time, and the selected seats then become available again.

### 7. Spend loyalty points at checkout
As a loyalty member, I can spend my points at checkout so that the points I have built up actually save me money rather than just sitting there.

This user wants to receive a price discount in exchange for their points.

Demo: [Story_7_Points.mp4](https://drive.google.com/file/d/10J6sp4iHBlI_ywTXheUYDvDV3ViXP6A_/view?usp=sharing)

### 8. Apply a promo code
As a student trying to keep costs down, I can use a promo code at checkout so that I get the discount that was advertised.

This user wants to receive a discount from a promo code.

Demo: [Story_8_Promo_codes.mp4](https://drive.google.com/file/d/1nhqMrpR-8Xv5aDQzrJj6pit5j6XI9fjG/view?usp=sharing)

### 9. Validate card details before payment
As a security-conscious customer, I can have my card details checked before any payment goes through so that a typo does not leave me wondering whether my booking actually went through or not.

This user wants card number verification.

Demo: [Story_9_Card_verification.mp4](https://drive.google.com/file/d/1kaDFEhpya09gdIVR9x9nkKN_qmjzzrDP/view?usp=sharing)

### 10. Confirmation email with PDF ticket
As a business traveller, I can get a proper confirmation email with a PDF ticket attached so that I have something clean to drop into an expense claim.

This user wants an email receipt.

Demo: [Story_10_Email_Receipt.mp4](https://drive.google.com/file/d/1RnYWMMP_GNhvANAYAEMrZ90vo6Kcu9QV/view?usp=sharing)

### 11. View all bookings in one place
As a frequent traveller, I can see all my bookings in one place so that I am not scrolling through old emails every time I want to check a trip.

This user wants a clean booking summary.

Demo: [Story_11_Manage_Bookings.mp4](https://drive.google.com/file/d/1UdQ-lGS0xbdcaYRuMfUHBB7-c8ZcJs7h/view?usp=sharing)

### 12. Open a support ticket against a booking
As a customer who needs to change something on a booking, I can open a support ticket against it so that a manager can sort it out for me without me having to ring up.

This user wants to be able to create a support ticket for a booking.

Demo: [Story_12_Support.mp4](https://drive.google.com/file/d/1YaJQmgrLsLblD0KmpMDhZyhoUbm31pQH/view?usp=sharing)

### 13. Freeze a customer account
As a flight manager, I can freeze a customer's account on the spot so that when someone phones in worried about suspicious activity, I can lock things down before anything else happens.

This manager wants to be able to freeze a customer's account.

Demo: [Story_13_Freeze.mp4](https://drive.google.com/file/d/1-qIG6bL3OKnY4cQDwp_-wk5MQV9_ZTHR/view?usp=sharing)

### 14. Manually adjust loyalty points
As a flight manager, I can add or take points off a customer's loyalty balance by hand so that I can fix points that did not credit properly, or hand out a goodwill gesture when something has gone wrong for them.

This manager wants to be able to add and remove points from a user's account.

Demo: [Story_14_Add_points.mp4](https://drive.google.com/file/d/16JxJpt2g2jJGEsztKxqu5B8Epcdw1Lc4/view?usp=sharing)

During this test, we noticed that the manager can currently add points but not remove them.

### 15. Add and remove flights from the schedule
As a flight manager, I can add new flights to the schedule and pull cancelled ones off it so that the flights customers can see and book are the ones we are actually running.

This manager wants to be able to add flights to the schedule and delete cancelled ones.

Demo: [Story_15__Manager_can_add_and_remove_flights.mp4](https://drive.google.com/file/d/1YuPKuXKsP2aHVYcnhCArbBRnKrNqFyfp/view?usp=sharing)

### 16. Change seats on an existing booking
As a flight manager, I can change the seats on an existing booking so that when something gets disrupted, I can move people around without making them rebook from scratch.

This manager wants to be able to change seats on an existing booking.

Demo: [Story_16_Change_Seats.mp4](https://drive.google.com/file/d/14TZ3d7xPOyqYkrKfhPytF8-wb7BBou66/view?usp=sharing)

### 17. View analytics dashboard
As a flight manager, I can open a dashboard with booking activity, popular routes, and ticket counts on it so that I can put together a report for senior management without having to dig raw data out of the system.

This manager wants a clean analytics page.

Demo: [Story_17_Analytics.mp4](https://drive.google.com/file/d/1KH-hHtwdbGfjtonHwhshRCdYpPVnXYlR/view?usp=sharing)
