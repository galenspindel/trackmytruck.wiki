G App and team/team member introductions
*

G Explanation of problem the app solves
* Feature missing from yelp.  Food trucks are mobile, yelp is built for static locations.  In SF they are stationary, but EVERYWHERE else you can never find them.  Some tweet, others update a website.  This brings all the foodtruck info to one place and links it to yelp for reviews
* Make this AS EASY AS POSSIBLE for food trucks -- three button daily use, all the yelp info already linked

T Demo of app, explaining key features and general workflow
* T -- User logs in, finds a truck for lunch.  Checks out Yelp reviews.  Loves it.  Wants to favorite.  Can't.  Registers. Favorites it.
* A -- Truck logs in the next day.  Zeros in on location.  Sets hours and special for the day.  Adjust location to save to database.  Pings location, user gets a text update telling them that the truck is close by.

Technologies used/not used and why
* A -- API -- google maps, yelp (wanted user auth, can't do it.  Limited info, but it's a site people already use.  Excels for static restaurants. Took advantage of this user base, and added in the dynamic component for mobile trucks) and twilio (allows us interact with users in the most direct approach, without them having to get on the website)
* A -- AJAX/jQuery --> manipulate the dom and get information from database
* G Node --> Realtime app.  Wanted to eventually use sockets.  The event/callback loop worked well with our app vision.  Wasn't the CRUD-heavy app that Rails excels in supporting
* G RethinkDB --> Changefeeds, no need to query, would push changes to the application.  While you can use a relational database with node, that would have been working against the asynchronous nature, rather than with it. NoSQL databases at their core require asynch calls, so it made sense to take advantage of this compliment.
* G Express --> Framework made getting node app up and running possible in this short amount of time.  Provided the structure to understand how node works
* Chose not to use front end framework and instead focus on successfully and completely diving in to node and rethink
--Angular and react did too much, our front end was very simple



T Major hurdles overcome; successes, what you're proud of
* RethinkDB -- Everything we knew about databases was out the window.  Since it accepts everything, no built in validation methods.  Asynchronous queries --> have to nest queries in order to query associations.  Every query has a callback.  BRAND NEW database, sparse documentation (August 11th -- FIRST stable release).  Didn't get to the changefeed aspect that drew us in, but we persisted and figured out how to make difficult technology work in a pressure-filled situation.

* Asynchronous calls --> page would render before async calls had finished.  Page would render with incomplete information, because database query hadn't finished.  Couldn't find the problem, because each part individually was working.  WE WERE THINKING SYNCHRONOUSLY.  Learned to work around.  Promises are the solution, 

* TINY TEAM -- Great and awful.  Communication was great, we were all up on each other all the time.  Easy to have discussions, check in, realize when things were getting sticky.  Galen sat in the middle of the two, simultaneously worked and managed what was going on on either side. The sheer amount of work that each person had to get done was significantly larger, particularly considering the new stack we were working with. 

**Slices were weird.  Beginning was basically a three-man pair, trying to tackle this new tech.  From there, all features were vertically sliced. --> feature post-its got CRAZY specific at this point

G Major hurdles NOT overcome, stretch goals not met; failures and difficulties and reflections on why
* At times, work around rather than with.  (Promises, database queries)
* Basically, all of these things not overcome are due to sheer timing, group size and new tech.
* Time expiration
* Security flaws -- didn't have enough time to build them in.  Functionality came first
* Testing suite 

G Team values, goals, agreements
* Thrice daily checkins 
Q&A


*Node -- Asynchronous Issues
*NoSQL Queries -- can only be queried asynchronously