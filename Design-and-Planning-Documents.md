**ALL UX TESTING IS IN THE TESTING WIKI**

***











Initial Wireframes

I started with wireframes before looking at any other airline sites. I've used flight booking sites enough to have an idea of what's needed, and I wanted the structure to come from our personas and user stories.

So, I went through each persona and user story and pulled out:
 * core functions the site needs (search, book, manage trip, check-in, loyalty)
 * main buttons + CTAs per page
 * user inputs at each step (dates, passengers, fare class, etc.)
 * info the user needs to see to make their next decision.


**Search Flights - Mark (business), Liam (planner)**· "As a business traveller, I can search for flights between two airports on a date that suits me”.

One-way/return toggle at the top as it changes which fields appear underneath. Inputs are stacked vertically to keep them clean on narrow screens.

<img width="334" height="239" alt="adnan doc" src="https://github.com/user-attachments/assets/32c36da0-2df4-453b-8b23-1b4be469d407" />



**Flight Results - Liam (planner), Mark (business)** · "only flights matching those details come back”.

I went with full-width cards so you can easily scan down the page. The prices are on the right, as that's usually the main thing people look at. I didn't want to use red/green on the results because it feels like the site is picking favourites, and it doesn't work for colourblind users. Red is only used for the no-match error.

<img width="906" height="629" alt="adnan doc 1" src="https://github.com/user-attachments/assets/58a5fcd5-624c-4724-b041-5397f9312703" />

**Pick Seats - Jess (family)** · "As a parent, I can pick seats together for everyone on the booking”.

The grid looks like a real cabin, so it's easy to map where you want to sit. I used three states (available, selected, taken) shown through shape and fill rather than colour alone, so it still works for colourblind users and meets WCAG.


<img width="991" height="485" alt="adnan doc 2" src="https://github.com/user-attachments/assets/606a7087-651e-4011-bdff-30f21ec9c1da" />


**Seats Held - Daniel (emergency), Jess ·** "As someone booking last-minute, I can have my seats held while I pay”.

This came from Daniel's time pressure. The timer is in red, so it's impossible to miss, and the note underneath tells you what happens when it hits zero. I kept the page empty, so attention stays on the timer and the proceed button.

<img width="840" height="669" alt="adnan doc 3" src="https://github.com/user-attachments/assets/bf77d552-05f6-4c67-ab0d-819456358ddf" />

**Sign In / OTP - Priya (security)** · "As a security-conscious customer, I can get a one-time code emailed to me when I sign in”.

I split this into two steps to make it clear they're separate stages. The verify button stays disabled until you've entered all 6 digits, which matches the acceptance criterion. The placeholder text disappears as soon as you start typing, and if the code is wrong or expired, you get a red error. It has the same styling as the other error states on the site to keep things consistent.

<img width="783" height="594" alt="adnan doc 4" src="https://github.com/user-attachments/assets/29082dda-15ab-4856-9917-425f8b136377" />


**My Bookings - Alex (vlogger), Rebecca (agent) ·** "As a frequent traveller, I can see all my bookings in one place”.

I have added stacked full-width cards, one per booking, so that you can see everything at a glance. Return flights are put together with their outbound counterparts, which meet the acceptance criterion. I also added a message if there are no bookings, as mentioned before, you never want to leave the user staring at a blank screen.

<img width="968" height="753" alt="adnan doc Y6" src="https://github.com/user-attachments/assets/904d7551-9694-41d5-8f3a-68093bdc2c3d" />


**Find My Booking - Graham (infrequent) ·** "As an infrequent customer I can pull up my booking with just a reference and my surname”.

Just two inputs and a button. I added the "no account needed" line explicitly because Graham gets anxious about being forced to register for things. The error box uses the same red styling as the rest of the site, which makes it feel consistent.

<img width="700" height="537" alt="adnan doc Y7" src="https://github.com/user-attachments/assets/8249461a-dc03-4b4b-81c5-8d9bb97d2639" />


**Open a Ticket - Customers needing changes ·** "As a customer who needs to change something, I can open a support ticket”.

Just a booking reference, a subject and a message box. Once submitted, the status row shows OPEN. I kept the page deliberately minimal. The request would then be sent to the manager, who would respond and notify the user. 

<img width="538" height="445" alt="adnan doc Y8" src="https://github.com/user-attachments/assets/e3909c62-bdae-4f52-824d-b34d3d44c954" />


**Manage Flights Mikaeel (flight manager) ·** "As a flight manager, I can add new flights and pull cancelled ones off”.

The add flight form sits on top with the schedule list underneath, so there’s a clear split between adding and managing. If a flight already has bookings, the delete is blocked, and a warning appears, which meets the acceptance criterion. The form is laid out in 2 columns because Mikaeel is usually working under time pressure on airport machines, so cramming everything into a single long column would slow him down and make it harder to find things.


<img width="610" height="880" alt="adnan doc Y9" src="https://github.com/user-attachments/assets/23ce1df3-ccbb-44b4-b794-7ee74a67655f" />


Once the wireframes were complete, I had a clear idea of what each page needed to include and who it was for. The structure and content came straight from the personas and user stories. What the wireframes didn’t cover was the visual side, stuff like typography, spacing, components, and overall feel, which I left out on purpose so it wouldn’t get in the way of the structure first. That's when I started looking at other airline sites for the design side. I went with KLM, Qatar and BA. 


***


**KLM**

KLM was the most influential factor in my final design. When I first opened the site, it didn’t look overly complex. It was simple but worked, which was exactly the balance I wanted.

<img width="602" height="81" alt="adnan doc Y10" src="https://github.com/user-attachments/assets/39c7df8f-1b67-4b9d-99a9-0d3380bcea2b" />



The bit I like most is the flight results page. Each flight shows the departure time on the left, the arrival on the right, and the three fare options next to it as separate cards. Having the fare cards laid out in the same row makes price comparison instant, saving time, which is what the personas require. You can easily see what business costs vs the economy without clicking through anything.
The button layout for the price was good from an accessibility standpoint as well. Having the price as proper buttons instead of a dropdown menu makes it easy for keyboard users to tab through and select one, which is key for my personas.

<img width="602" height="49" alt="adnan doc Y11" src="https://github.com/user-attachments/assets/ecf09fa0-e228-400a-8941-fc50869a2b6a" />


The navbar was the other thing I liked. Just the four things people go to on an airline site for. The active page has a subtle, small underline that looks good.

KLM's whole design is white space and limited in colour. I wanted to keep the site mostly white for two reasons. 

 1. You get high contrast with dark text, which helps with WCAG.
 2. It’s also simple, as buttons become more obvious and stand out.



**Qatar Airways**
Qatar Airways was the next considerable influence. KLM gave me the layout ideas; Qatar Airways gave me the styling ideas. In the same way, KLM's site is simple but feels more elegant due to soft corners, subtle shadows, and better use of images, which make the Qatar Airways site feel more premium.


<img width="602" height="186" alt="adnan doc Y12" src="https://github.com/user-attachments/assets/8599745b-409e-4e6c-962e-3385e5740ecb" />



The landing page was the main bit of inspiration I took from them. The banners use real photography, e.g. staff in a hotel lobby. KLM's site is great, but it feels corporate, whereas Qatar feels more like an airline thanks to the photograph banners. I wanted to implement something similar on my own landing page, so I used AI image generation to create something on-brand for us. I gave it our logo and a stock-style image of a staff member checking in a passenger, and asked it to produce a version with our branding. That’s the banner image you see on my landing page for managing accounts now. 

That makes me want to use more AI-generated images on the site. Depending on the backend, I plan to implement this in our loyalty scheme. The idea is to generate a mock AMEX-style loyalty card with our branding, so that when someone signs up, they get an actual visual representation of their card.



<img width="602" height="167" alt="adnan doc Y13" src="https://github.com/user-attachments/assets/bdcd08d1-c4a0-473d-a5a1-c9d6fcc242b5" />


The other main inspiration I took from the Qatar Airways website is the box to search for flights in. The rounded corners, soft shadows, etc., make it look as if it’s lifted above the background. 

Also, the search fights button is obvious and helps the user navigate the site. I took a lot of inspiration from this for my own search box, specifically the rounded corners + shadow combo.

The final airline I used for ideas on how to style the website was British Airways, for the flight results header and the fonts. KLM's website is great for the actual flight cards, but the top of that page feels a bit cluttered.

<img width="1053" height="257" alt="adnan doc Y14" src="https://github.com/user-attachments/assets/9f960308-cbb2-46ca-9315-ac5a1cfd2336" />



An equivalent BA manages the same area much better. There's a clear "Outbound flight" title at the top, and then the Filter and Sort dropdowns sit on either side with plenty of space around them.

So, my plan for my own results page is a mix of the two. I’m taking BAs' structure for the page header, so the title and filter/sort, and then using something like KLM's flight card design below it for the actual results.

The other thing I took from BA was the font. Their headings are quite large but thin, which gives an elegant look and fits the simple direction I am aiming for. I’m planning to use a similar approach across the site, heading sizes paired with a lighter font weight. It also works well for accessibility; larger headings are easier for users with visual impairments, and a strong hierarchy means both screen readers and sighted users get a clear sense of the page's layout.


**Initial Mock-ups**

With the wireframes finished and the visual research done, the next step was turning the ideas into actual designs. I built these in Canva to start with. I simply wanted enough of an idea to start coming from.

The mock-ups don’t include every error state or edge case from the wireframes on purpose. Adding all of those would have taken a long time, and the point of these designs was getting an idea of what I wanted to code rather than documenting every screen.

<img width="572" height="431" alt="Picture15" src="https://github.com/user-attachments/assets/6e9038dd-0f58-4aec-a36d-b2508ee64428" />


**Flight Search + Results**

This is the booking page, which contains the details the user put into the search flights box and returns a list of flights matching that search. It directly meets the core search user story. Mark and Liam can enter two airports, a date, and a passenger count, and get a list of relevant flights back, with the sort options above the results. Each result card shows the airline, flight number, departure and arrival times, route, price, seats remaining, and a clear "Select" button on the right.

This was the design I was happiest with from these mock-ups. It follows the KLM-inspired card layout from the research, the right-aligned price decision from the wireframes carries through, and the sorting controls give Liam the comparison ability he needs.

<img width="378" height="283" alt="Picture16" src="https://github.com/user-attachments/assets/0c264e9e-4aa1-47ea-a3d8-f8607fa1a00f" />



I was not pleased with how this modal came out. The idea was good, i.e. placing all the info a user might want before committing (airline, aircraft, baggage allowance, refund policy, cancellation policy, seat map link). However, when seeing it laid out visually, it’s obvious the page was overloaded. This was confirmed after seeking some 3rd party feedback. They mentioned there’s too much text, the four-quadrant layout is busy, and the user must read across the entire modal before deciding whether to continue.

The bigger issue is that this directly works against Mark, who has a five-minute walk-away rule and explicitly doesn’t want extra steps slowing the booking down. If the flight details page makes him stop and read four blocks of policy text before he can hit "Confirm & Continue", that’s the kind of issue his persona was built to avoid. So, this design is one I’m going to rework.

This is a good example of why building these mock-ups was useful, even where they didn’t work.

<img width="378" height="277" alt="Picture17" src="https://github.com/user-attachments/assets/d8b545ba-9516-4d70-a467-5665fced7e5a" />



This is the design I made for the register-an-account page. It’s planned to be for when users sign up to our loyalty program. The buttons and inputs are all there, i.e. full name, email, password, confirm password, then create account or switch to log in. Even before the code, we have placed a strong emphasis on security, as shown in the bottom text box. This directly serves Priya’s persona, who won’t sign up to a site if she can’t see what it’s doing with her credentials. We plan to add features such as encryption, hashing, session expiry, and one-time pins throughout our project to ensure we meet all security requirements. 

I didn’t mock up every error state at this stage, e.g., wrong password, email already in use, weak password, etc., since these were all designed in the wireframes, but creating separate Canva pages for them would have taken a lot of time for little extra insight. 

These mock-ups provided a good starting point for the real frontend and flagged at least one significant problem (the overloaded flight details page) before I wrote any code. The decision to rework that page rather than carry it forward is itself part of the design process. 


***

***



**Translating Designs into the Frontend 1st Iteration**

With me having created the Canva models serving as a starting reference, I started building the actual site. At this point, only the frontend had been implemented; the backend hadn’t been connected, so most of the buttons were nonfunctional.  The point at this stage was to begin the visuals and page structure in real code.

**Landing/Home Page  (First Draft)**

<img width="602" height="766" alt="Picture18" src="https://github.com/user-attachments/assets/df244cb1-6ec8-4748-9e27-b114cff81a72" />


The landing page had some elements from the Qatar Airways inspiration. The top banner section used an AI-generated image (Gemini) of our own aircraft with the Astraeus branding, similar to what Qatar Airways did, i.e., featuring an image at the top. Underneath that is the search bar from the wireframes (From / To / Date / Passengers / Search), keeping the booking flow accessible from the moment the user lands.

The “Manage Account” also uses an AI image of a staff member checking in a customer with the airline's branding, again created by Gemini.  It definitely gives the website a personal feel. The four “Featured Destinations” have placeholder images because I was unsure what content would go there, and I thought four different itineraries were unnecessary. I was happy with the structure, but the colours didn’t look right. The website felt plain rather than minimal. In the next iteration, I planned to add more colours and content whilst still keeping it minimalist and simple.

**Seat Map (First Draft)**

<img width="572" height="662" alt="Picture19" src="https://github.com/user-attachments/assets/8a6202c3-ad20-4de2-ba31-1a9a27b8b123" />


For my first iteration of the seat map design, the grid layout worked well; it looked like a real cabin, had clear row/column labels, and the legend used positions and colour (not colour alone) to encode state. Continue was disabled until a seat was picked, matching the wireframe spec.

Two things need fixing in the next pass:

* No separation between cabins — the plane was one continuous block. Real planes have distinct cabins (First / Business / Premium Economy / Economy) with different prices, so the boundaries need to be visible. 

* Cabin class isn't identifiable from a seat — a seat in row 2 looked identical to one in row 12, even if one is Business and one is Economy. This can’t be solved with more colour, so cabins would be labelled by section instead.

**Checkout (First Draft)**

<img width="911" height="925" alt="Picture20" src="https://github.com/user-attachments/assets/cc736a4f-6166-482f-9c57-4cda05a8218c" />


The checkout page was one of the harder ones to begin designing and I had to go back and look at other examples. The aim was to give users a summary view of everything they’re buying and an easy way to add extras such as baggage, meals, insurance, priority boarding, lounge access, and fast-track security. Priority boarding was kept as an optional extra because it matters to users like Jess (a family with a pram and a young kid) and to anyone who needs extra help, such as wheelchair users.
What’s working:

The layout is clean, the order summary tracks the cart while they pick extras, and the gold member bit at the top ("James Davidson · Gold Member · 32,450 Avios points") gives loyalty members a small visual reward without being in your face. 

What needed fixing:

* Price was read from the URL. The flight price was passed through the URL, which means anyone can change it before checkout. When I was testing it, I set the price to -£100, which would mean the airline owes me money, which isn’t allowed. The price needed to come from the server, not a URL parameter.

* Values were hardcoded. Most of the extra prices and the order summary were hardcoded instead of coming from real data, which needed sorting once it was properly wired into the backend.

* No guest checkout. You had to be logged in to even get to this page, but Graham's persona needs guest booking, i.e. book once, get a reference, no account needed. 

This was a first draft of the checkout. Visually, I thought it was good, but there was real work to do on the data side.


***

**Product Owner Meeting + New Wireframes**

Once the initial frontend was in a decent state, we sat down with our product owner to walk her through the designs. The feedback on the UI itself was mostly positive, but she made one fair point: at this stage, the frontend wasn't actually hooked up to the backend, so none of the real integration was something I could show off. She also brought up a few new features she wanted added:

* Promo codes at checkout
* Multiple currencies shown in flight search results
* Manager analytics dashboard
* Freezing / unfreezing customer accounts
* Manually adding or removing loyalty points
* Responsiveness across the whole site

When we checked the features the product owner wanted against the existing personas, almost all of them already had a user behind them. The exceptions were the manager analytics, account freezing, and points adjustment features, which didn't really fit any of the personas we had. So we wrote two new ones. Mikaeel (flight manager/operations) and Rachel (rewards collector) to make sure these features were being built for actual users who would use the system and benefit from the changes. Both are written up in full on the personas wiki.
 
For the frontend changes, I went back to designing wireframes for the manager-side pages, especially since they were the most complex new pages we were asked to build. The simpler pages (currency dropdown on the search bar, responsiveness changes) didn’t need new wireframes because they were small modifications to existing layouts. The four wireframes I produced are below.



<img width="862" height="672" alt="Picture21" src="https://github.com/user-attachments/assets/9a5bae51-1b8f-45fe-9455-28a4ee612c15" />


**Based on the persona Musaddak (student)** -  "As a student trying to keep costs down, I can use a promo code at checkout"

<img width="355" height="469" alt="Picture22" src="https://github.com/user-attachments/assets/f6bb7b07-7c19-4c42-9fea-645aa44d9ead" />


**Based on the persona Mikaeel (flight manager)** · "As a flight manager, I can freeze a customer's account on the spot"


This is a manager page, so the layout prioritises speed. Hence, the ability to search by email/name at the top, action buttons at the bottom in different colours, and freeze/unfreeze are designed so that only one is active at a time, depending on the current account status.

The "after freeze →" row at the bottom shows the state change, so the manager gets immediate confirmation that the action worked, satisfying the acceptance criterion that frozen accounts are blocked from holding seats and checking out.



<img width="1122" height="782" alt="Picture23" src="https://github.com/user-attachments/assets/4e68cef2-20be-424b-a46a-316f4cf3540e" />



**Based on the persona Mikaeel **· "As a flight manager, I can open a dashboard with booking activity, popular routes, and ticket counts"

The layout follows a clear visual hierarchy. The top row is the three most important KPIs since the numbers people look at most go at the top and centre. The middle is a ranked list of popular routes. The bottom is the time chart for bookings this week.

I deliberately did not use red or green on the bookings chart. The dashboard is meant to be neutral, so colour shouldn't imply "good" or "bad" performance; it's only there to mark out the data.


<img width="1125" height="894" alt="Picture24" src="https://github.com/user-attachments/assets/cfcfaaf2-ff33-425b-8ce7-0610ce81cfa0" />



**Based on the persona Rachel (rewards collector), Mikaeel** · "As a flight manager, I can add or take points off a customer's loyalty balance by hand"

The layout goes top to bottom in the order you do the task. First, who it's for; then their current state; then the direction of the change; then the amount; then the reason; then confirm. The add and remove buttons are toggle switches, so only one can be active at a time. The current balance is highlighted because it's the most important number on the screen; the manager needs to see it before making any change. The amount field has basic validation: no negative numbers, and you can't remove more points than the user actually has. 

**Manager Flight View (1st Draft)**

<img width="1520" height="588" alt="Picture25" src="https://github.com/user-attachments/assets/f97bb678-df88-437b-bf16-902ce63885f4" />

This is the first draft of the manager-side flight view.
From a functional perspective, there's now a working table of upcoming flights pulled from the database and an Add Flight form at the top, both serving Mikaeel's user story for adding/removing flights from the schedule.

What's working: 

The data is live, the table structure is working (Flight ID/airports / date / times/length/price/actions), and the add-flight form has all the fields needed.

What needs fixing:

* The header is inconsistent with the rest of the site. The header bar uses a different style to the customer pages, i.e, no Astraeus logo, no nav. It needs to match the rest of the site's headers.

* No way to navigate back to the manager's home. Once a manager is on this page, they're stuck unless they edit the URL, so it needs a back link.

* No entry point to the manager pages at all. Currently, the only way to access the manager section is to manually type the URL, which is obviously not a viable solution. 

* Remove buttons are greyed out. The delete logic isn't finished yet, so they're disabled 

* No way to view past flights. Only upcoming flights are shown. Mikaeel will need historical data, too, for reporting


**Manager Edit Bookings (1st Draft)**

<img width="1053" height="393" alt="Picture26" src="https://github.com/user-attachments/assets/7b556cfa-8a9a-4399-ade3-d44512e6d019" />


The bookings management page lets managers view all passenger bookings and filter them by booking ID or user ID. 

What's working: 
* Bookings are loading from the backend, and the filter form is functional. Table layout is clear.

What needs fixing:
* The edit button doesn't do anything yet. Bookings can be viewed but not edited. The Edit action is a placeholder
* No customer notification flow. When a manager edits a booking, the user story acceptance criterion requires that the customer be emailed about the change however, this is not built yet
* The header is inconsistent with the rest of the site. Same issue as the flight view page.
* No way to navigate back to the manager's home. Same problem as the flight view page

**Final Pages **

There were other pages that also went through incremental improvements during development. However, due to report length constraints, only the pages with the most significant changes and development progress have been highlighted in detail.

The next section presents the final drafts of the completed pages. While these are a few examples shown, many additional refinements were also made across the wider system.

**Landing/Home Page  (Final)**

<img width="762" height="1622" alt="Picture27" src="https://github.com/user-attachments/assets/cf15d09c-d508-48e8-8908-d37655082769" />


The landing page was improved significantly from the earlier draft. The updated colours made the site look more appealing and interactive compared to the original version. The use of navy and red sections adds contrast and structure, and they are also the colours of the logo. 

The featured destination cards have also been styled. They are now used as information for lounges, destinations, refund policies, and in-flight entertainment.

There is also a fully functional footer that highlights awards and provides a direct route to the manager side of the code. 

Compared to the first draft, this version feels much more distinctive and complete, rather than being a standard airline template.


**Seat Map (Final)**

<img width="446" height="549" alt="Picture28" src="https://github.com/user-attachments/assets/dee97671-bd4e-472f-81d7-42e3a0b4306f" />


The seat map has also been improved compared to the earlier version. 

The two major issues previously were that there was no separation between cabins and no way to identify seat classes; these have now been resolved.

The cabin layout is now divided into clearly labelled sections for Business Class, Premium Economy, and Economy, with spacing between each cabin. This allows users to immediately see which section they are allowed to choose seats from. Also, each cabin class now uses its own colour gold for Business Class, teal for Premium Economy, and green for Economy. This means users can identify seat classes directly from the seat itself rather than relying only on row numbers.

Seats outside of the user’s class are greyed out and cannot be selected. This prevents users from accidentally booking seats in the wrong class, reducing confusion and improving usability for less confident users. 

Seats temporarily held during another user’s checkout process are also greyed out for the duration of the hold. This stops situations where multiple users attempt to reserve the same seat at the same time. Once the hold expires, the seat automatically becomes available again.

**Manager Flight View (Final)**

<img width="602" height="282" alt="Picture29" src="https://github.com/user-attachments/assets/4f84246a-8acf-4302-84d4-1e61540a08f2" />


The manager's flight view has been significantly improved from the earlier draft as well. The biggest improvement is the header, which now matches the customer-facing side of the site with the Astraeus branding, Star Alliance logo, and full navigation bar. There is now also a manager navigation section (Flight View, Edit Bookings, Analytics, Accounts, Support), so managers can navigate the system properly without changing the URL. 

Also, there is a new “Add Airport” form below the Add Flight section. Managers can now add airports to the system using IATA codes.

The flights table now includes filters for Upcoming, Past, and All flights, fixing the earlier issue where only future flights could be viewed. This is important for reporting and analytics, as managers also need access to historical flight data.

Although the screenshot cuts part of the table off, the page supports horizontal scrolling, so the action buttons on the right-hand side are still accessible.

*Edit Booking (Final)*

<img width="817" height="1832" alt="Picture30" src="https://github.com/user-attachments/assets/3d4710fa-751d-4ffe-a0b7-24dc770b4715" />


The bookings page has been finished compared to the earlier draft. Previously, managers could only view bookings, but they can now edit and delete them, as required by Mikaeel’s user stories.

Bookings are now split into clear sections for booking details and passenger details, with separate save buttons for each section. This makes it easier to update small pieces of information without resubmitting the entire form.

The “Delete Entire Booking” button is clearly separated in red to avoid accidental clicks.

The page header and navigation now match the rest of the manager-side system, making it feel consistent with the wider Astraeus site.

There was a small rendering issue in the earlier draft, where the “Title” field appeared twice in the passenger section, which has now been fixed.

The following section therefore provides a condensed summary of the remaining pages, alongside the main design decisions and the user stories or personas they were designed around.

The MS criteria requires detailed justification of design changes, which the earlier sections cover for the most significant frontend files such as the landing page, seat map, manager flight view, and manager bookings pages. Documenting every single page in the same depth would make this report very long.

The following section therefore provides a condensed summary of the remaining pages, alongside the main design decisions and the user stories or personas they were designed around.

payment/confirmation.html — Booking confirmation page where the booking reference is the main focus, ensuring users can quickly find and save the information they need.

manage-account/index.html — User profile and loyalty dashboard combined into one page so users can immediately see their points balance after logging in.

booking/view-booking.html — Guest booking lookup page using only a booking reference and surname, allowing users to manage bookings without creating an account.

log_in/index.html — Login page with OTP verification..

support/support.html — Customer support ticket 

manager/home/manager_home.html — Main manager dashboard providing access to all management tools from one place, including promo code and customer email functionality.

manager/analytics/analytics.html — Analytics dashboard showing booking trends, route popularity, and ticket metrics using charts and KPI cards.

manager/accounts/accounts.html — Account management page allowing managers to freeze, restore, or delete accounts and manually adjust loyalty points.

manager/support/support.html — Support ticket management system where managers can review, resolve, or reject customer tickets, with email updates sent automatically to users.


***


**Pilot Accessibility Study and WCAG Audit**

A pilot study was carried out using a keyboard-only user. The first time, the participant wasn't able to complete the booking process due to a number of accessibility issues still present when the test was carried out. Some form fields had no labels, and parts of the seat map were difficult to understand without a mouse.

Following this, a thorough WCAG accessibility review was carried out using WAVE across the project. There were lots of issues e.g. missing alt text, missing form labels, missing skip-navigation links, weak ARIA support, and accessibility problems in dynamically generated elements.

The frontend was also edited to be fully responsive across different screen sizes aswell. Before, a few pages were partially broken on smaller devices, with layout overflow, cropped content, and inconsistent spacing. These errors have been sorted.

After these issues were fixed, the pilot test  was done again. They were then able to successfully complete the booking in 9 minutes and 8 seconds using keyboard-only navigation. The project returned with 0 WAVE errors across the tested pages.



***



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


<img width="155" height="177" alt="Booking" src="https://github.com/user-attachments/assets/37151171-f4ba-449a-83ba-be9a75b2675f" />
<img width="175" height="93" alt="BookingSeat" src="https://github.com/user-attachments/assets/72046fd3-3ebe-48f0-980f-a8070ef22b73" />
<img width="226" height="272" alt="BookingService" src="https://github.com/user-attachments/assets/684e60a2-4d04-4395-891d-cb6f4137171e" />



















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


<img width="159" height="166" alt="Passenger" src="https://github.com/user-attachments/assets/af47124f-e432-40a5-9189-eefa87d8d8fd" />
<img width="182" height="168" alt="PassengerService" src="https://github.com/user-attachments/assets/271abd8e-0555-4a3c-ae3f-8ce3fd8080c6" />



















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



<img width="159" height="152" alt="PriceHold" src="https://github.com/user-attachments/assets/4bcc010b-d50f-4d34-9470-f2eefd43e27c" />

<img width="170" height="143" alt="PriceHoldService" src="https://github.com/user-attachments/assets/378b3b60-64d1-4b4b-9d6e-3524f729700c" />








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



<img width="169" height="81" alt="LoyaltyAccount" src="https://github.com/user-attachments/assets/71ca50f0-c66b-410a-aa19-603faa982d27" />
<img width="176" height="163" alt="LoyaltyService" src="https://github.com/user-attachments/assets/6a6a9469-33fa-460e-9fc0-cdd0e563b993" />


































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

<img width="150" height="200" alt="SupportTicket" src="https://github.com/user-attachments/assets/6bbcd595-2a77-4511-911c-70454c3a562d" />
<img width="159" height="131" alt="TicketDTOs" src="https://github.com/user-attachments/assets/2c058607-8e96-49fe-9621-820b362d0d2e" />
<img width="174" height="161" alt="TicketService" src="https://github.com/user-attachments/assets/55cf825a-2815-4251-b085-ecabc8d6428c" />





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

**Here is our complete class diagram**

<img width="1280" height="647" alt="complete class diagram ss" src="https://github.com/user-attachments/assets/11ba710b-dd4b-4c94-9036-ef23ae412451" />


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

