## Goal:
Enhance the web application's functionality by incorporating user authentication for voting, enforcing a one-vote-per-user-per-poll-question policy, enabling users to change their votes during the voting period, and providing clear login and logout options for visitors.

## Milestone:
1. User authentication will be introduced, requiring visitors to log in before they can vote.
2. Each visitor will be limited to one vote per poll question.
3. Visitors will have the ability to change their votes during the voting period, with new votes replacing the old ones.
4. Poll detail pages will indicate the choice previously selected by a user for a poll they have already voted on.
5. The polls index page will feature links for both login and logout.

## Features:
1. Authentication will be required for visitors before they can vote in polls.
2. Enforce a one-vote-per-user-per-poll-question policy.
3. Users will have the capability to change their votes during the voting period, with the new vote superseding the old one.
4. Poll detail pages will display the choice previously selected by a user who has voted in that poll.
5. The polls index page will provide convenient links for both logging in and logging out.

## Acceptance Criteria:
1. Visitors must log in to vote in polls; unauthenticated visitors will be prompted to log in.
2. Each visitor is allowed only one vote per poll question.
3. Users can change their votes during the voting period, and their new vote replaces the old one.
4. Poll detail pages correctly display the choice previously selected by a user who has voted.
5. The polls index page includes accessible links for both logging in and logging out.