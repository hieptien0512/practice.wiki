![ERD](https://user-images.githubusercontent.com/68257921/123213404-2b61c780-d4f0-11eb-8730-d8f54f0104af.png)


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
|  status| survey open or not |
|  is_close| the survey is close or not  |
## Survey_Question
|  Field |Description   |
|---|---|
| _id  | questionID created automatically autoincrement  |
|  survey_id | reference to id in Survey table  |
|  question|  question contain |
## Survey_Question_Answer
|  Field |Description   |
|---|---|
| _id  | answerID created automatically autoincrement  |
|  survey_id | reference to id in Survey_Question table  |
|  answer|  answer contain |
## Survey_Answer_User
|  Field |Description   |
|---|---|
| _id  | userAnswerID created automatically autoincrement  |
| user_id | reference to id in user table |
|  survey_id | reference to id in Survey table  |
|  survey_question_id | reference to id in Survey_Question table  |
|  survey_question_answer_id | reference to id in Survey_Question_answer table  |


