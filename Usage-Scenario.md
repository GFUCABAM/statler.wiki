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
