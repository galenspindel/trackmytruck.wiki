G App and team/team member introductions
*

G Explanation of problem the app solves
* Feature missing from yelp.  Food trucks are mobile, yelp is built for static locations.  In SF they are stationary, but EVERYWHERE else you can never find them.  Some tweet, others update a website.  This brings all the foodtruck info to one place and links it to yelp for reviews
* Make this AS EASY AS POSSIBLE for food trucks -- three button daily use, all the yelp info already linked

T Demo of app, explaining key features and general workflow
* User logs in, finds a truck for lunch.  Loves it.  Favorites it.
* Truck logs in the next day.  Pings location, user gets a text update telling them that the truck is close by

A Technologies used/not used and why
* Node --> Realtime app.  Wanted to eventually use sockets.  The event/callback loop worked well with our app vision.  Wasn't the CRUD-heavy app that Rails excels in supporting
* RethinkDB --> Changefeeds, no need to query, would push changes to the application
* Express --> Framework made getting node app up and running possible in this short amount of time.  Provided the structure to understand how node works
* API --> google maps, yelp and twilio

G Team values, goals, agreements
* Thrice daily checkins 

G Major hurdles overcome; successes, what you're proud of
* RethinkDB -- Everything we knew about databases was out the window.  Since it accepts everything, no built in validation methods.  Asynchronous queries --> have to nest queries in order to query associations.  Every query has a callback.  BRAND NEW database, sparse documentation (August 11th -- FIRST stable release).  Didn't get to the changefeed aspect that drew us in, but we persisted and figured out how to make difficult technology work in a pressure-filled situation.

* TINY TEAM -- Great and awful.  Communication was great, we were all up on each other all the time.  Easy to have discussions, check in, realize when things were getting sticky.  Galen sat in the middle of the two, simultaneously worked and managed what was going on on either side. The sheer amount of work that each person had to get done was significantly larger, particularly considering the new stack we were working with. 

**Slices were weird.  Beginning was basically a three-man pair, trying to tackle this new tech.  From there, all features were vertically sliced. --> feature post-its got CRAZY specific at this point

T Major hurdles NOT overcome, stretch goals not met; failures and difficulties and reflections on why
* Basically, all of these things not overcome are due to sheer timing, group size and new tech.
* Time expiration
* Security flaws -- didn't have enough time to build them in.  Functionality came first
* Testing suite 


Q&A


*Node -- Asynchronous Issues
*NoSQL Queries -- can only be queried asynchronously