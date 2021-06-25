# Summary
Sign In Page is the page where users start logging in to use Survey Tool.

![signinpage](https://user-images.githubusercontent.com/68257921/123359200-0e340400-d597-11eb-90be-a16c977e4dd5.png)

## Item List
- Item-1: Email Field
- Item-2: Password Field
- Item-3: Error Field
- Item-4: Sign In button
- Item-5: Don't have an account link
- Item-6: Survey tool logo

## Operations
- When users click on item 4:
  - Item-1,2: The system check if value valid [Return](https://github.com/hieptien0512/practice/wiki/Sign-In-Page#returns), if not [Throws](https://github.com/hieptien0512/practice/wiki/Sign-In-Page#throws) and Item-3 show the error
- When users click on item 5:
  - Users will be redirected to Sign Up Page
- When users click on item 6:
  - Users will be redirected to Landing Page

# Technical Specifications

## Parameters of request
- GET /Login_Controller.php
- POST /Login_Controller.php

| Change type | Parameters | Value  | Note             |
|-------------|------------|--------|------------------|
| Add         | email      | String | Email of user    |
| Add         | password   | String | Password of user |

## Restrictions
- Email field: must be a valid email and cannot be all white space, is required and the max length is 40.
- Password field: must be between 6 and 50 characters, is required.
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
