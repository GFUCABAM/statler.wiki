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
A request for details of a specific play will come into this function and be translated into a query for the database. The database will send the information back to the function, which will parse it and send it back to the client as json. The information returned will include a list of the top two play reviews.

 3. Function for posting a review
     1. Function summary <p>
The user can enter text into a submission box that will add their review to the play and update the play’s rating.
     2. Processing narrative (PSPEC) for function <p>
This function will handle API calls to post a review. (These calls originate when the user presses the “post” button.) It will receive json containing the review text from the client. It will send this review text to the “rate review” function, which will return a number representing the positivity of the sentiments in the review. A review object will be created in the database containing the text and the rating. This review object will be added to the list of reviews for the corresponding play. The play’s rating attribute (which is an average of the positivity numbers of all its reviews) needs to be updated to reflect the new review’s positivity number. A status code is then sent back to the client, indicating that the review was successfully posted. The client will then display the new review to the user who posted it to indicate that it was received. However, unless it was determined to be a "top review," other users will not be able to see it. 
     3. Design Constraints
There could be a race condition due to asynchronous requests from users posting reviews at the same time. This would manifest itself by causing the play’s rating to become corrupted. One possible solution is to implement the averaging function at the database level, to make it transactional.

 4. Function for rating a review
     1. Function summary <p>
This function will accept a review’s text and return a corresponding rating based on the language API.
     2. Processing narrative (PSPEC) for function <p>
Accepts the review from the “post review” function and assigns it a rating. Returns this rating back to the caller. The rating will be calculated with the aid of an open-source library (https://github.com/vivekn/sentiment). An HTTP POST request will be sent to http://sentiment.vivekn.com/api/text/, which will return a json response of the form:
{ "result": { "sentiment" : "Positive", "confidence" : 3.422451 } } 
from which a ranking can be parsed and returned.