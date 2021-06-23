# Purpose
- Sign Up allow users to create a new Survey Tool account. The account will hold the information provided by users and send them to the server.

# Endpoint
- POST /Input_User_Controller.php

# Parameters
| Change type | Parameters | Value  | Note                 |
|-------------|------------|--------|----------------------|
| Add         | email      | String | Email of user        |
| Add         | password   | String | Password of user     |
| Add         | name       | String | Name of user         |
| Add         | phone      | String | Phone number of user |

# Returns
- Returns success create user (password is hashed before sending to the server). 

  - Status code: 200


## Throws
- Error-1: Returns the error message if the email is duplicated.

  - Status code: 400

 Parameters | Value  | Note                 |
 -----------|--------|----------------------|
 message    | String | "Duplicate email!"   |

- Error-2: Email, name, phone, password is undefined

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Please enter all fields required: name, phone, email and password"|

- Error-3: Email, name, phone not allow all white space or empty

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Name is empty"|

- Error-4: Name can not be more than 40 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Name is longer than ${NAME_MAX_LENGTH} characters"|

- Error-5: Phone must be 10 numeric

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Phone is invalid"|

- Error-6: Email can not be more than 40 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Email is longer than ${EMAIL_MAX_LENGTH} characters"|

- Error-7: Password can not be more than 50 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Password is longer than ${PASSWORD_MAX_LENGTH} characters"|

- Error-8: Password is shorter than 6 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Password is shorter than ${PASSWORD_MIN_LENGTH} characters"|