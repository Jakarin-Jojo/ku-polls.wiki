# Goal
Add user authentication and allow each user only 1 vote per poll.

User authentication will be done using boring old username-password authorization, which Django calls “ModelBackend”.
# Features
1. Anyone can view the list of polls and poll results.  
2. Only an authenticated user can submit a vote.  
3. An authenticated user can only change his vote during a poll’s voting period by his new vote replacing his old vote.  
4. The polls can show the list choices which an authenticated user has previously voted on.
# Task
see [Project Board for Iteration 3](https://github.com/Jakarin-Jojo/ku-polls/projects/3)
# Acceptance Criteria  
1. Viewers can view the list of polls and polls results but can not vote for polls.
2. An authenticated user can submit a vote.  
3. The authentication system can work correctly.  
4. The polls show the list choices which an authenticated user has previously voted on.  
5. All unit tests pass.