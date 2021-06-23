# Purpose
* Sign in into the Survey Tool website to be able to use its services.

# Endpoint
* POST /Login_Controller.php

# Parameters 
| Change type | Parameters | Value  | Note             |
|-------------|------------|--------|------------------|
| Add         | email      | String | Email of user    |
| Add         | password   | String | Password of user |

# Returns
* Return session contains the id and name of the user who has just signed in.
  - Status code: 200

| Parameters          | Value  | Note                                                          | Example                                     |
|---------------------|--------|---------------------------------------------------------------|---------------------------------------------|
| $SESSION[user_id]   | String | A string contain id of user                                   | "3"                                         |

# Throws
- Error-1: The password sent is incorrect

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that user entered an incorrect password                   | "Password incorrect"|

- Error-2: The email has not been registered yet

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Email does not exist"|

- Error-3: Email and password is undefined

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Please enter all fields required: email, password"|

- Error-4: Email and password is empty

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Email is empty"|

- Error-5: Email more than 40 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Email is longer than ${EMAIL_MAX_LENGTH} characters"|

- Error-6: Password more than 50 character

  - Status code: 400

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that the email was not registered                         |"Password is longer than ${PASSWORD_MAX_LENGTH} characters"|