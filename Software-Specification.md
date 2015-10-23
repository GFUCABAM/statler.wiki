1. **Introduction** <p>
Project Statler is an online system that allows playgoers to review plays from Ten! Ten! Ten!, a production by the George Fox University theater department. The webpage uses sentiment analysis to automatically rank plays according to the sentiments users express in their reviews. Plays are displayed in an ordered list, with the most positively reviewed plays placed at the top of the list.

 1. Goals and objectives
     1. Highest-level philosophical goals
          * To add an engaging, interactive element to Ten! Ten! Ten! playgoers’ experience
          * To provide Ten! Ten! Ten! directors and staff with valuable community feedback
          * To create a beautiful, well-written, modern, standards-compliant web application which team members can take pride in.
          * To provide Team CABAM with an authentic, educational, enriching software engineering experience
     2. High-level software goals
          * Create an online system that allows users to review plays from Ten! Ten! Ten!
          * Collect, analyze and store playgoers’ reviews
          * Use sentiment analysis to rank plays
          * Present system intuitively, informatively, and enjoyably

 2. Software context <p>
Each year, George Fox University hosts Ten! Ten! Ten!, a showcase of the theater department’s top directors. Many students and community members attend and enjoy the event. Many entertainment contexts include a forum for public feedback and ranking: Rotten Tomatoes is a prime example. Statler provides a similar experience to the attendees of *Ten! Ten! Ten!*.

 3. Major constraints <p>
20% of the project must be outsourced to another team. This will add a level of complexity to our design by having to let someone else build part of our project.
 
2. **Usage scenario**

 1. User profiles <p>
Two primary user groups can make use of the software:
      * **Playgoers** who wish to review a play they have seen, view play rankings, or view play reviews.
      * **Play directors, actors, and associates** who wish to see rankings and reviews of their plays, in order to receive feedback on what aspects viewers enjoyed the most, and what aspects could be improved.

 2. Use-cases
      * Viewing play rankings
      * Viewing play reviews
      * Posting a play review
      * Seeing which plays are being shown, and viewing play descriptions and general play information

 3. Special usage considerations <p>
The system must be sensitive to potential negative impacts on its users - particularly those involved in play production. The two most obvious dangers are overly negative reviews, and choosing worst plays.
     1. Overly negative reviews
         1. Problem <p>
Any system which solicits honest reviews from the community at large is at risk of collecting overly negative or hostile reviews. This danger is magnified by the anonymous nature of the reviews. The system must avoid directing hatred towards the event’s contributors.
         2. Proposed Mitigation <p>
Technology similar to that with which we gage positive/negative sentiment could be applied to the level of undue hostility. At the most basic levels, reviews could be scanned for profanity. If deemed necessary (see note below), we can investigate more sophisticated hate detection engines. An extreme option would be to manually approve reviews prior to display.
     1. Choosing Worst Plays
         1. Problem <p>
If Statler gains sufficient user traction, being judged the best play could be quite a positive achievement. Unfortunately, being judged the worst play could be similarly negative. We don’t wish to expose participants to degrees of criticism outside the theater department’s comfort zone.
         2. Proposed Mitigation <p>
We could avoid having a worst play by fuzzing the bottom results - probably the bottom 50%. Thus, if we assume there are ten plays, the first five will appear with an ordered ranking, but the bottom five will all be unranked, and will be displayed at random.

        *Note:* We are currently communicating with the theater department to determine the proper degree of caution in these areas.

3. **Functional Model and Description** <p>
Statler consists of several client and server components, as well as communication infrastructure between them. <p>
The website is based on a Representational State Transfer (REST) architecture. When a user visits the webpage, the web server sends the user the HTML and JavaScript code that make up the client-side application. Next,  this client-side application queries an API server for the data it needs to display. Depending on which web page is being displayed, the data requested may either be an ordered list of all plays, or the information and reviews about a specific play. <p>
![System Architecture](https://cloud.githubusercontent.com/assets/12008786/10328309/ceb3426c-6c67-11e5-9c61-db65f686bffe.PNG) <p>
This model has three levels: the client, the API server, and the database. (The app server is out of the picture once the page has been served.) Each of the layers can be broken down into a number of communicating pieces: <p>
![UML](https://cloud.githubusercontent.com/assets/12008786/10328343/11ec28aa-6c68-11e5-9e13-f1e8d431927f.PNG) <p>
When a review is posted, it is sent from the client-side application to the API server. The API server uses a sentiment evaluation function, which assigns a number to the review representing its positivity or negativity. The numbers associated with each review of a given play are averaged to determine the rank of that play. <p>
A discussion of each of the functions on the API server level follows.

 1. Function for getting list of plays
     1. Function summary <p>
Query the database for a list of plays and return json data to the client to be displayed
     2. Processing narrative (PSPEC) for function <p>
A request for a list of plays will come into this function and be translated into a query for the database. The database will send the information back to the function, which will parse it and send it back to the client as json.

 2. Function for getting play details
     1. Function summary <p>
Query the database for specific play details and return json data to the client to be displayed
     2. Processing narrative (PSPEC) for function <p>
A request for details of a specific play will come into this function and be translated into a query for the database. The database will send the information back to the function, which will parse it and send it back to the client as json. The information returned will include a list of play reviews.

 3. Function for posting a review
     1. Function summary <p>
The user can enter text into a submission box that will add their review to the play and update the play’s rating.
     2. Processing narrative (PSPEC) for function <p>
This function will handle API calls to post a review. (These calls originate when the user presses the “post” button.) It will receive json containing the review text from the client. It will send this review text to the “rate review” function, which will return a number representing the positivity of the sentiments in the review. A review object will be created in the database containing the text and the rating. This review object will be added to the list of reviews for the corresponding play. The play’s rating attribute (which is an average of the positivity numbers of all its reviews) needs to be updated to reflect the new review’s positivity number. A status code is then sent back to the client, indicating that the review was successfully posted. The client will then display the new review in the webpage’s list of reviews.
     3. Design Constraints
There could be a race condition due to asynchronous requests from users posting reviews at the same time. This would manifest itself by causing the play’s rating to become corrupted. One possible solution is to implement the averaging function at the database level, to make it transactional.

 4. Function for rating a review
     1. Function summary
This function will accept a review’s text and return a corresponding rating based on the language API.
     2. Processing narrative (PSPEC) for function
Accepts the review from the “post review” function and assigns it a rating. Returns this rating back to the caller. The rating may be calculated with the aid of an open-source library. One such library is at https://github.com/vivekn/sentiment. 

4. **Data Model and Description**

 1. Data Overview <p>
The system’s primary data objects consist of plays, lists of plays, and play reviews. The application’s data objects span the height of the system, stored in the database, transformed by the API, and interchanged with the client via JSON. The client renders the data into HTML and, in the case of reviews, generates data. <p>
In this section, each data entity is described in concept at the domain level, and in implementation at the JSON and SQL levels.

 2. Domain Data Description <p>
     1. Entity Relationship Diagram: <p>
![ERD](https://cloud.githubusercontent.com/assets/12008786/10328313/ced32474-6c67-11e5-9a27-9a5e32da3cc4.PNG)

     2. Play <p>
A play represents a specific Ten! Ten! Ten! performance. It includes the play’s name, description, participants, and related information. Relationally, each play is part of one or more play lists and has a collection of reviews, from which its average rating is calculated. The derived rating, though a concrete number at the implementation level, never appears to the user on any objective scale. Instead, it is used solely to rank plays relatively.

     3. Review <p>
Reviews are posted by website users, in reference to a specific play. A review’s text is user-generated and user-retrievable. A review also includes a time of submission, and a rating of the play. The review’s rating is not explicitly set or seen by the user. Instead, automated sentiment analysis generates the rating by analyzing the review’s text. The user sees the rating’s impact solely through its effect on the play’s relative ranking.

     4. Play List <p>
A play list represents an arbitrary, named, partially ordered collection of plays. The list’s indices are nullable, and a null index denotes the play belongs to an unordered collection at the end of the list. Lists exist in a few places throughout the system: The lists of plays run each night, and the ranked list are examples. Note that the plays run each night never change, but the indices of the ranked plays do.

 3. JSON Representation <p>
     1. API Endpoints: <p>
<pre>/api/play/&lt;play_id&gt; - supports: GET
/api/play/&lt;play_id&gt;/image.jpg - supports: GET
/api/play/&lt;play_id&gt;/reviews - supports: POST, GET
/api/play-list/&lt;play_list_id&gt; - supports: GET</pre>

     2. Play <p>
Retrieving a play includes all related data, with the exception of its image. the image is served separately, and the target url is part of the play object body.
<pre>GET /api/play/&lt;play_id&gt;
{
    "id": "romeo-and-juliet",
    "title": "Romeo & Juliet",
    "director": "J. J. Abrams",
    "actors": "Robert Downey Jr., Miss Piggy",
    "showTimes": "April 1st (night 1)",
    "description": "A Retro 60's sci-fi take on Shakespeare's classic.",
    "imageUrl": "api/plays/romeo-and-juliet/image.jpg",
    "rank": 3
}</pre>

     3. Review <p>
         1. Inbound <p>
When posted to the server, a review contains only the submitted text. The server will add the timestamp and rating before persisting it to the database.
<pre>POST /api/play/&lt;play_id&gt;/reviews
{
    "text": "This play was :-)"
}</pre>
         2. Outbound <p>
When retrieved, the reviews will contain their timestamp (in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) compliant format) for the sake of ordering on the client side. The explicit rating, however, will never be shown to the user. (Recall that plays will only be ranked relatively, not rated independently. Each play’s reviews will come back in a collection, and a POST (from above) will return a single record in the same format.
<pre>GET /api/play/&lt;play_id&gt;/reviews
[
    {
        "text": "This play was :-)",
        "date": "2015-09-27T22:54:00"
    },
    ...
]</pre>

     4. Play List <p>
A play list is a json collection of entries, each of which includes a play and an index.  Note that the list index will be nullable (equivalently, omittable). Though the method of generating play lists may differ at the server level, those differences are below the JSON level, and each list will be displayed to the client in the same format.
<pre>GET /api/play-list/&lt;play_list_id&gt;
[
{
    "index": 1,
    "play": {
        "id": "romeo-and-juliet",
        "title": "Romeo & Juliet",
        "director": "J. J. Abrams",
        "actors": "Robert Downey Jr., Miss Piggy",
        "showTimes": "April 1st (night 1)",
        "description": "A Retro 60's sci-fi take on Shakespeare's classic."
        "imageUrl": "/plays/romeo-and-juliet/image.jpg"
        "rank": 3
    }    
},
...
]</pre>

 4. Database Representation
     1. Database diagram: <p>
![Database](https://cloud.githubusercontent.com/assets/12008786/10328344/12106fb2-6c68-11e5-93e3-9a4e99943700.PNG)

     2. Play <p>
The play table will be (from the web app’s perspective) static. Thus, the table can only hold non-changing information about the play, as reflected in the diagram above. The two titles refer to the verbose, human readable title (“Romeo & Juliet”) which will be displayed in the HTML and the lowercase, hyphen-separated url_title (“romeo-and-juliet”) which will be incorporated into page and API paths. Each play’s rank will not be included in this table. Instead, it will be extracted from the review table. This table will only be modified by system administrators.
     3. Review <p>
The review table will will store a record for each play review. Each review will be referentially tied to a specific play. Reveiw insertion will own most of the database-side processing, and the review table will own the play’s ratings:
Reviews are inserted into the database via a stored procedure, which averages the ratings for all reviews of the specified play and includes that average rating in the review’s play_rating, additionally timestamping the review. To handle concurrent reviews, this procedure is locking and atomic. Each play’s current rating is then extracted by selecting the play_rating of the most recent review of that play.
     4. Play List <p>
Only some play lists are persistent: The list of plays run each day, or the unordered collection of all plays, for instance, are stored in the database. Others, like the list ordered by popularity, are instead generated at request-time. The lists contained in this table are solely modified by database administrators.

5. **Web Page Storyboard and UI Mockup** <p>
The main page will have an ordered list of plays, ordered according to their rating which was determined automatically using text analysis. <p>
![list of plays page](https://cloud.githubusercontent.com/assets/12008786/10328317/cee076b0-6c67-11e5-8e63-1f5d0807a429.png) <p>
Clicking on a play directs the user to another page, which provides details for that play and shows its user reviews. There is also a box that allows the user to post their own review. <p>
![play detail page](https://cloud.githubusercontent.com/assets/12008786/10328318/cee20598-6c67-11e5-92a3-4ea8d274d59b.png) <p>
If time allows, a landing page will also be implemented. The purpose of this page is to encourage users to post reviews. The page will display the plays in chronological order. When the user clicks a play, a popup will appear, allowing them to post a review. After the review is posted, they will be able to choose between rating another play, viewing the ranked list of plays, or viewing the play’s details page. <p>
![landing page](https://cloud.githubusercontent.com/assets/12008786/10328315/ced59a4c-6c67-11e5-8345-840e3c3af14c.png) <p>
![landing page - post](https://cloud.githubusercontent.com/assets/12008786/10328310/cec67b20-6c67-11e5-823e-ec184827d7fb.png) <p>
![landing page - done posting](https://cloud.githubusercontent.com/assets/12008786/10328316/ced5d49e-6c67-11e5-9d26-5fbf9a327ff3.png) <p>
(This mockup uses placeholder images.) <p>

6. **Restrictions, Limitations, and Constraints** <p>
    This project is taking on a real world application but by no means has any funding behind it. To fully develop and deploy this software will take a lot of innovation on our part as well as the utilization of free and open source programs to help achieve the end goal. <p>
    Along with the limitation of funds, 20% of the project must be outsourced to another team. Instead of building the project entirely ourselves, there will have to be communication between teams as part of our project is outsourced and as part of another team’s project is given to us. <p>
    This project has a major time constraint for the end of the semester and the debut of the Ten! Ten! Ten! production. <p>
 
7. **Validation Criteria** <p>
A documented website and database requirements for validation criteria will help provide a baseline for both validation and verification of functionality. The validation process cannot be completed without an established site requirements specification (see Requirement Section)

 1. Defect Prevention <p>
Website interface and database quality assurance needs to focus on preventing the introduction of defects into the site/database development process and not on trying to "test quality" after the site goes live. All testing is very limited in its ability to detect defects in code. The complexity of most website language options, and multiple standards, prevent testing of all possible environments with all possible combinations. All forms of development testing are a necessary activity at all levels. In all cases, testing is not sufficient to establish confidence that the website and database will be fit for its intended use. <p>
In order to establish that confidence, as the developers, we are going to use a mixture of methods and techniques to prevent and detect errors. Our method of testing will include the development environment (an application normally used by the average user), the language itself, and risks common to database environments. We will not be able to verify the user-end of the environment, but the database and website will be tested to assure best possible output.

 2. Classes of tests <p>
*Browser View Options:* Classes of testing will include an online testing service. Without the ability to setup all possible environments that a user might present to our server, an online automated testing service will help. The online service automatically captures full page screenshot images of the website in various browsers within various OS platforms. This option presents a preview of the website design in browsers with or without Flash, Java and JavaScript to provide possible user views. One service is known as browser-screenshots Browsershots. It is a tremendously widespread option that provides screenshots of your website within minutes of a request. This will allow us to test from the user’s point of view on different browsers and systems. <p>
![Test Suite](https://cloud.githubusercontent.com/assets/12008786/10328314/ced34666-6c67-11e5-9ac4-063579155436.PNG) <p>
*Web Page Validator:* A validator is a software program provided by w3schools to check a website against the web standards defined during the testing. Before starting the testing, the user can select the standard that were used for coding. When a validator is used to check HTML, XHTML or CSS documents, the service returns a list of errors found, according to the chosen standard. It also provides an option to show the error with corrections. It is a requirement to validate all web pages before publishing and deploying them. <p>
http://www.w3schools.com/html/demo_html.asp <p>
*Data load testing tool:* HammerDB is an open source database load testing and benchmarking tool for Oracle, SQL Server, TimesTen, PostgreSQL, Greenplum, Postgres Plus Advanced Server, MySQL,  Redis and Trafodion SQL on Hadoop. <p>
http://www.hammerdb.com/ <p>
*Performance QA Testing:* This site is trying to centralize efforts on performances QA testing: available hardware, available tools, and continuous benchmarking efforts of database systems. As the leader in PostgreSQL, it was created to allow members of the open source PostgreSQL community to have enterprise class hardware to test on before deployment. All testing within the open source community will include industry standard workloads: OLTP, DSS and BI. Other testing will be oriented to improve scalability and management of large data sets (loading, backups, restores, replication, etc). <p>
https://wiki.postgresql.org/wiki/Performance_QA_Testing <p>

 3. Expected software response <p>
Each of the testing modules will provide us with error descriptions and user perspective to provide a clear understanding of project development progress. Each testing phase is performed at all stages of development to prevent any undesirable feature in the end product. 
      * Land on an initial page
      * Show plays and their current rankings
      * Allow for reviews to be posted

 4. Performance requirements <p>
The server and database connections should be heavy enough to handle many requests at one time, as well as service them at a fast pace. Both of these will be handled with little delay to the user.
      * Requests to the server will be handled in under 4 seconds (not including the time to send the data over the internet).
      * Restrict data input to qualified data
      * Secure, not allowing SQL injection
 
8. **Appendices**
 1. Technologies
     1. Database <p>
Statler’s will make use of a relational SQL database, implemented with [PostgreSQL](http://www.postgresql.org/).
     2. Server <p>
We will write our server components in [Python](https://www.python.org/), using the [Django](https://www.djangoproject.com/) framework. Two Django apps will run alongside each other, one serving the site’s web pages, and the other serving the application’s RESTful API.
     3. Client <p>
The client will be an HTML5 web app. Pages will be served as self-filling templates, and will fetch data from the API upon landing on the client. Layout will be assisted by the [Bootstrap framework](http://getbootstrap.com/), and API consumption will be handled through [jQuery](https://jquery.com/).
     4. Administration <p>
A unified, enterprise-grade product administration system is outside the scope of this project. SQL data generation and other administrative tasks will be completed ad-hoc, or supplemented with python scripts where appropriate.
 2. Product Strategies <p>
Statler’s success hinges upon generating a nontrivial user-base. To support this effort, we hope to market alongside Ten! Ten! Ten! in the following ways:
      * Postcard-sized advertisements, posted alongside Ten! Ten! Ten! posters across campus.
      * Handouts at the door, on the night of the show.
      * A show program note
      * A mention in the announcements prior to the show

      We are currently communicating with the theater department to secure their approval and assistance.