![Domain KU Polls (Revised)](https://github.com/CondricNay/ku-polls/assets/108450436/97bdd221-110c-4365-9b4d-3fc806aa8a48)

The domain model you've provided represents a simplified structure for a system related to polls and voting, and it's created using PlantUML notation. Here's an explanation of the key elements in this domain model:

1. **Question**:
   - Represents a poll or survey question that users can answer.
   - Contains attributes such as `choice` (referring to the available answer choices), `creator` (the user who created the question), `question_text` (the text of the question itself), `pub_date` (the date when the question is published), and `end_date` (the date when the question closes for voting).

2. **Choice**:
   - Represents an individual answer choice for a question.
   - Contains attributes such as `question` (the question to which this choice belongs), `votes` (referring to the votes received for this choice), and `choice_text` (the text of the answer choice).

3. **User**:
   - Represents a user of the system.
   - Contains attributes such as `username`, `password`, `email`, `first_name`, and `last_name` to store user information.

4. **Vote**:
   - Represents a vote cast by a user for a specific choice in a question.
   - Contains attributes such as `choice` (the choice that was voted for) and `voter` (the user who cast the vote).

**Relationships**:
- There is a one-to-many relationship between `Question` and `Choice`, indicating that a question can have multiple answer choices.
- There is a one-to-many relationship between `Choice` and `Vote`, showing that a choice can receive multiple votes.
- There is a one-to-one relationship between `User` and `Vote`, representing that a user can cast one vote for a choice.
- The arrow between `User` and `Vote` signifies that a user can cast a vote, and the `vote >` label indicates the direction of this action.

**Explanation**:
- This domain model is designed to represent a system where users can create and answer polls or survey questions.
- Users can create questions, each of which can have multiple answer choices.
- Users can vote for their preferred choices in the questions.
- Information about users, questions, choices, and votes is tracked to manage the polling system effectively.