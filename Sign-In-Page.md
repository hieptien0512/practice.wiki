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


# Returns
* Return session contains the id and name of the user who has just signed in.
  - Status code: 200

| Parameters          | Value  | Note                                                          |
|---------------------|--------|---------------------------------------------------------------|
| $SESSION['login]   | object | Contain user object                                   |

# Throws
- Error-1: Invalid password or email

| Parameters | Value  | Note                                                                                              | Example |
|------------|--------|---------------------------------------------------------------------------------------------------|---------|
| message    | String | A string that indicates a error message that user entered an incorrect password or email                  | "Invalid password or email"|

