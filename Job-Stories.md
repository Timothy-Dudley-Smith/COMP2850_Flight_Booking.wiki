**_As a security-conscious customer I can get a one-time code emailed to me when I sign in So that even if my password leaks, no one can get into my account without my inbox too._**

* Given I've entered my email and password correctly, when I hit log in, then a code is sent to my email and I'm taken to a screen to enter it.
* Given a code has been sent to me, when I enter it within a certain amount of time, then I'm logged in.
* Given more than the allocated time when I try to enter it, then it's rejected and I'm told the code has expired.
* Given I type the code wrong, when I submit it, then login is refused and I stay on the same screen to try again.


_**As an infrequent customer I can pull up my booking with just a reference and my surname So that I don't have to make an account for a trip I'm taking once a year.**_

* Given I have my booking reference and the surname on the booking, when I enter both on the lookup page, then I'm shown my flight, seats, and passenger details.
* Given the reference and surname don't match, when I submit the lookup, then nothing is shown and I'm told the details don't line up.
* Given I've just booked as a guest, when checkout finishes, then a booking reference and full itinerary are emailed to me.





_**As a business traveller I can search for flights between two airports on a date that suits me So that I'm not wading through results that have nothing to do with where I'm going.**_

* Given I've picked a departure airport, an arrival airport, and a date, when I run the search, then only flights matching those details come back.
* Given nothing matches what I'm looking for, when the search finishes, then I'm told there are no flights rather than just shown a blank page.
* Given I'm booking a return, when I enter both an outbound and return date, then I see options for both legs of the trip together.





_**As a planner I can see which seats are still available before I commit So that I'm not halfway through checkout when I find out the flight is full.**_

* Given I've picked a flight, when I open the seat map, then only available seats can be selected.
* Given another booking is already holding a seat, when I look at the seat map, then that seat is shown as unavailable.
* Given a hold on a seat runs out, when the seat map reloads, then that seat shows as available again.


As a parent planning a family trip I can pick seats together for everyone on the booking So that we're not scattered around the cabin with kids on their own.

* Given I'm booking for more than one person, when I open the seat map, then I can pick up to as many seats as I have passengers.
* Given I haven't selected enough seats yet, when I try to move on to checkout, then I'm stopped and told how many more I still need.
* Given I've chosen my seats, when I move into the price hold step, then those exact seats are reserved for me.



