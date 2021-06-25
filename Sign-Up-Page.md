# Summary
Sign Up Page is the page where new users can register a new account to use Survey Tool services.

![signuppage](https://user-images.githubusercontent.com/68257921/123360839-307a5180-d598-11eb-9332-6d30e8bb2c43.png)

## Item List
- Item-1: Email Field
- Item-2: Password Field
- Item-3: Name Field
- Item-4: Phone Number Field
- Item-5: Error Field
- Item-6: Sign Up Button
- Item-7: Already have account? field
- Item-8: Logo  Tool

## Operations
- When users click on item 6:
  - Item-1,2,3,4: system check if valid format [Return](https://github.com/hieptien0512/practice/wiki/Sign-Up-Page#returns), if not [Throws](https://github.com/hieptien0512/practice/wiki/Sign-Up-Page#throws) and Item-5 will show the error.
- When users click on item 7:
  - Users will be redirected to Sign In Page.
- When users click on item 8:
  - Users will be redirected to Landing Page.

# Technical Specifications

## Parameters of request
* GET /Input_User_Controller.php
* POST /Input_User_Controller.php

| Change type | Parameters | Value  | Note                 |
|-------------|------------|--------|----------------------|
| Add         | email      | String | Email of user        |
| Add         | password   | String | Password of user     |
| Add         | name       | String | Name of user         |
| Add         | phone      | String | Phone number of user |
# Returns
- Returns success create user (password is hashed before record in to DB). 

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

- Error-6: Email can not be more than 50 character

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

