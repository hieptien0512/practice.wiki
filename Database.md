![ERD](https://user-images.githubusercontent.com/68257921/123354674-4c78f580-d58e-11eb-9f94-0e43c60a24b0.png)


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
| order | autoincrement 1 to 10 for order question|
## Choice
|  Field |Description   |
|---|---|
| _id  | answerID created automatically autoincrement  |
|  survey_id | reference to id in Survey_Question table  |
|  answer|  answer contain |
| create_time | for order choice by time |
## User_Answer
|  Field |Description   |
|---|---|
| _id  | userAnswerID created automatically autoincrement  |
|  survey_question_id | reference to id in Survey_Question table  |
|  survey_question_answer_id | reference to id in Survey_Question_answer table  |


