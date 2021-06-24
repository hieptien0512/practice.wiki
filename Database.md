![ERD](https://user-images.githubusercontent.com/68257921/123237658-0bd69900-d508-11eb-84e0-90118352e89d.png)


# Collection
## User
|  Field |Description   |
|---|---|
| _id  | userID created automatically autoincrement  |
|  email|  user's email for logging in |
|  password| bcrypt hash user's password for login  |
|  name | display name of user  |
|  phone | user's phone number  |
| is_admin | user role for normal or admin |
## Survey
|  Field |Description   |
|---|---|
| _id  | surveyID created automatically autoincrement  |
| user_id | reference to id in User table |
|  name | survey's name  |
|  description| survey's description  |
|  status| number type, 0:created, 1:open, 2:close |
## Question
|  Field |Description   |
|---|---|
| _id  | questionID created automatically autoincrement  |
|  survey_id | reference to id in Survey table  |
|  question|  question contain |
## Choice
|  Field |Description   |
|---|---|
| _id  | answerID created automatically autoincrement  |
|  survey_id | reference to id in Survey_Question table  |
|  answer|  answer contain |
## User_Answer
|  Field |Description   |
|---|---|
| _id  | userAnswerID created automatically autoincrement  |
|  survey_question_id | reference to id in Survey_Question table  |
|  survey_question_answer_id | reference to id in Survey_Question_answer table  |


