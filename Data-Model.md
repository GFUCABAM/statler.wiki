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
Retrieving a play includes all related data, with the exception of its image. The image is served separately, and the target url is part of the play object body.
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
When retrieved, the reviews will contain their timestamp (in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) compliant format) for the sake of ordering on the client side. The explicit rating, however, will never be shown to the user. (Recall that plays will only be ranked relatively, not rated independently.) Each play’s reviews will come back in a collection, and a POST (from above) will return a single record in the same format.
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
            "play":
            {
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
The review table will will store a record for each play review. Each review will be referentially tied to a specific play. Review insertion will own most of the database-side processing, and the review table will own the play’s ratings:
Reviews are inserted into the database via a stored procedure, which averages the ratings for all reviews of the specified play and includes that average rating in the review’s play_rating, additionally timestamping the review. To handle concurrent reviews, this procedure is locking and atomic. Each play’s current rating is then extracted by selecting the play_rating of the most recent review of that play.
In order to determine the top reviews for each play, any review with a high (arbitrarily determined) sentiment ranking will also be given a quality rating. (Reviews with lower sentiment ratings will keep a placeholder quality rating). Then, a play's top positive reviews will be checked against their respective quality ratings and the top two will be chosen as the top reviews for that play. These top reviews will be added to the /api/play/<play_id> endpoint.
     4. Play List <p>
Only some play lists are persistent: The list of plays run each day, or the unordered collection of all plays, for instance, are stored in the database. Others, like the list ordered by popularity, are instead generated at request-time. The lists contained in this table are solely modified by database administrators.