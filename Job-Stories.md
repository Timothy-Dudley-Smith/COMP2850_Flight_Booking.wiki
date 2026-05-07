**_1. As a security-conscious customer I can get a one-time code emailed to me when I sign in So that even if my password leaks, no one can get into my account without my inbox too._**

* Given I've entered my email and password correctly, when I hit log in, then a code is sent to my email and I'm taken to a screen to enter it.
* Given a code has been sent to me, when I enter it within a certain amount of time, then I'm logged in.
* Given more than the allocated time when I try to enter it, then it's rejected and I'm told the code has expired.
* Given I type the code wrong, when I submit it, then login is refused and I stay on the same screen to try again.


_**2. As an infrequent customer I can pull up my booking with just a reference and my surname So that I don't have to make an account for a trip I'm taking once a year.**_

* Given I have my booking reference and the surname on the booking, when I enter both on the lookup page, then I'm shown my flight, seats, and passenger details.
* Given the reference and surname don't match, when I submit the lookup, then nothing is shown and I'm told the details don't line up.
* Given I've just booked as a guest, when checkout finishes, then a booking reference and full itinerary are emailed to me.





_**3. As a business traveller I can search for flights between two airports on a date that suits me So that I'm not wading through results that have nothing to do with where I'm going.**_

* Given I've picked a departure airport, an arrival airport, and a date, when I run the search, then only flights matching those details come back.
* Given nothing matches what I'm looking for, when the search finishes, then I'm told there are no flights rather than just shown a blank page.
* Given I'm booking a return, when I enter both an outbound and return date, then I see options for both legs of the trip together.





_**4. As a planner I can see which seats are still available before I commit So that I'm not halfway through checkout when I find out the flight is full.**_

* Given I've picked a flight, when I open the seat map, then only available seats can be selected.
* Given another booking is already holding a seat, when I look at the seat map, then that seat is shown as unavailable.
* Given a hold on a seat runs out, when the seat map reloads, then that seat shows as available again.


_**5. As a parent planning a family trip I can pick seats together for everyone on the booking So that we're not scattered around the cabin with kids on their own.**_

* Given I'm booking for more than one person, when I open the seat map, then I can pick up to as many seats as I have passengers.
* Given I haven't selected enough seats yet, when I try to move on to checkout, then I'm stopped and told how many more I still need.
* Given I've chosen my seats, when I move into the price hold step, then those exact seats are reserved for me.

_**6. As someone booking a last-minute flight I can have my seats held while I pay So that the flight doesn't disappear halfway through checkout.**_

* Given I've picked my seats and confirmed the hold, when the hold is created, then those seats are taken off the map for everyone else for a while.
* Given my hold is still active, when I finish paying then my booking goes through with the seats I held.
* Given my hold has run out, when I try to pay, then the booking fails, the hold is dropped, and the seats go back into the pool.



_**7. As a loyalty member I can spend my points at checkout So that the points I've built up actually save me money rather than just sitting there.**_

* Given I have a loyalty balance, when I'm at checkout, then I can see how many points I have and what they're worth.
* Given I have enough points for the discount I want, when I redeem them, then the total drops by that amount and the points come off my balance.
* Given I try to spend more points than I actually have, when I confirm, then the redemption is refused and I'm told my balance isn't high enough.


_**8. As a student trying to keep costs down I can use a promo code at checkout So that I get the discount that was advertised.**_

* Given I enter a code that's valid and active, when I apply it, then the discount shows in the total before I pay.
* Given I've already used the code before, when I try to apply it again, then it's rejected and I'm told it's been used.
* Given the code doesn't exist or has been switched off, when I apply it, then it's rejected and the total stays the same.


**_9. As a security-conscious customer I can have my card details checked before any payment goes through So that a typo doesn't leave me wondering whether my booking actually went through or not._**

* Given I've typed a card number that isn't valid, when I submit payment, then it's stopped before processing and I'm told the number is wrong.
* Given the expiry date I've entered is in the past, when I submit payment, then it's rejected and I'm told the card has expired.
* Given my card details look fine but the payment fails anyway, when the result comes back, then I'm told the payment didn't go through and my hold is still in place so I can try again.



_**10. As a business traveller I can get a proper confirmation email with a PDF ticket attached So that I have something clean to drop into an expense claim.**_

* Given my checkout has gone through, when the booking is created, then I get a confirmation email with the route, date, seats, and total I paid.
* Given I've booked a return, when the confirmation is sent, then both legs are in the same email.
* Given the confirmation email is being sent, when it goes out, then a PDF ticket covering the flights is attached.


_**11. As a frequent traveller I can see all my bookings in one place So that I'm not scrolling through old emails every time I want to check a trip.**_

* Given I'm logged in, when I open my bookings page, then every booking on my account is listed with the flight details.
* Given a booking has a return leg, when I look at it in the list, then both flights are shown together.
* Given I haven't booked anything yet, when I open the page, then I'm told that rather than shown a blank page with nothing on it.


_**12. As a customer who needs to change something on a booking I can open a support ticket against it So that a manager can sort it out for me without me having to ring up.**_

* Given I've got my booking reference, when I submit a ticket with a request type and message, then a ticket is created with status OPEN and linked to my booking.
* Given a manager resolves my ticket, when the status changes to RESOLVED, then I get an email with whatever note they left.
* Given a manager rejects my ticket, when the status changes to REJECTED, then I get an email explaining why.



_**13. As a flight manager I can freeze a customer's account on the spot So that when someone phones in worried about suspicious activity, I can lock things down before anything else happens.**_

* Given a customer's account is active, when I freeze it from the accounts page, then the account is marked frozen.
* Given an account is frozen, when that customer tries to start a price hold, then it's refused and they can't get to checkout.
* Given I've frozen an account, when I unfreeze it later, then the customer can hold seats and check out as normal again.



_**14. As a flight manager I can add or take points off a customer's loyalty balance by hand So that I can fix points that didn't credit properly, or hand out a goodwill gesture when something has gone wrong for them.**_

* Given a customer has a loyalty account, when I add points to it, then their balance goes up by exactly that amount.
* Given I've adjusted a customer's balance, when they next look at their loyalty page, then the new total is what they see.


_**15. As a flight manager I can add new flights to the schedule and pull cancelled ones off it So that the flights customers can see and book are the ones we're actually running.**_

* Given I'm on the flight management page, when I submit a new flight with valid details, then it shows up in customer searches for that route and date.
* Given a flight has no bookings on it, when I delete it, then it comes off the schedule and disappears from search.




_**16. As a flight manager I can change the seats on an existing booking So that when something gets disrupted, I can move people around without making them rebook from scratch.**_

* Given a booking exists, when I move it to seats that are currently free, then the booking is updated and those new seats are taken off the map.
* Given I try to assign a seat that's already on someone else's booking, when I save, then the change is refused and I'm told the seat isn't available.
* Given I've changed seats on a booking through a resolved support ticket, when the ticket is closed, then the booking reflects the new seats and the customer is emailed.

_**17. As a flight manager I can open a dashboard with booking activity, popular routes, and ticket counts on it So that I can put together a report for senior management without having to dig raw data out of the system.**_

* Given there's booking data in the system, when I open the analytics page, then I can see total bookings, upcoming flights, and open ticket counts.
* Given bookings have been made on lots of different routes, when the dashboard loads, then the most popular route is highlighted and the rest are ranked underneath.



Once we'd written our first pass of user stories we sat down and walked through them against the feature list and personas. A few things shifted as a result. We'd originally put a lot of weight on customer-facing stories, things like search, seat selection, and checkout, since those are the bits a typical user actually touches. But once we lined the stories up against the features the product owner had asked for, it was obvious that the manager side needed a lot more coverage than we'd given it. Freezing accounts, adjusting loyalty points by hand, managing flights, updating bookings, and pulling analytics were all separate features with their own logic.