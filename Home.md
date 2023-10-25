Welcome to the user-models-group-project-team-apple wiki!

Team Apple:
- Ioana Cojocaru - S5002117
- Yorick Juffer - S1993623
- Constantinos Kyriakides - S3686310

## Project idea description
We will design an experiment testing the effects of varied contextual information on learning and memory retrieval. The pool of participants will be divided into three experimental conditions. The quiz topic is the same in every condition and the same questions are provided in each group. In the condition of the first group, there will be no context provided for each flashcard, therefore having only the fact to be learned. In the second condition the participants will receive some contextual information in the form of an additional piece of information, therefore enriching the contextual information of the item. In the third and last condition the participants will receive the item question, one additional piece of context (again as a sentence related to the given item) as well as a related image. At the end of the experiment we will examine the effect of contextual information on learning performance by comparing the learning performance of the participants in each group.

## Cold start

<u>How a cold start could potentially affect users starting to use our app?</u>
<br />
To counteract the cold start problem we thought of two different approaches:
* Pre-test <br />
Provide every user with an initial test (e.g., with 3 items per continent) so that we can create a start-up user model that has a rough idea of the knowledge for that user. This can be used to initialize the different variables of the algorithm depending on how well a user knows the capitals of each continent. A disadvantage of this approach is that merely providing 3 items as a measure of knowledge for a whole continent may be inadequate, however in the interest of time the initial test should be relatively short.

* Averaged data from previous participants <br />
Another approach could be to initially collect data from 20 participants, and average their data so as to form an average-user-model. These parameters would be used to tune the algorithm of the app and consequently determine an estimate for the knowledge of the average user. Although this is not as personalized as the approach above, it nevertheless guarantees that the starting parameters will be relatively close the level of knowledge of most users.


## Testing the system
In order to test our system, we will have participants do a session of one hour in which they will try to learn the capitals of different countries in the world. To see whether added context helps the remembering process, we will have each item randomized for every participant. This means that for one participant the item "France - Paris" might be in condition 1, while for another participant, this same item might be in condition 2. With this, we will test whether the reaction time improves with different conditions or not. For the different conditions, we have:

- Condition 1: No context - The front of the flashcard contains the question (e.g. What is the capital of France?), while the back of the flashcard shows whether the answer is correct or not (e.g. The capital of France is Paris).
- Condition 2: Text context - The same front of flashcard, while the back shows the correct answer plus some text context.
- Condition 3: Text and image context - Same as condition 2, but an image is added to the back of the flashcard which is in line with the text.
- Condition 4: Question context - Adding a question on the front of the flashcard which relates to the context on the back of the flashcard.





