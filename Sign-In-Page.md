# Summary
Sign In Page is the page where users start logging in to use Survey Tool.

![signinpage](https://user-images.githubusercontent.com/68257921/123043955-3c90d280-d423-11eb-99b2-75dc06fff450.png)

## Item List
- Item-1: Email Field
- Item-2: Password Field
- Item-3: Sign In button
- Item-4: Don't have an account button
- Item-5: Survey tool logo

## Operations
- When user access this page:
  - Users fill in two fields `Email` and `Password` if they want to log in.
- When users click on item 3:
  - Item-1-Error: The system check if the `Email` in Item-1 exists or is valid, if not error will pop up.
  - Item-2-Error: The system check if the `Password` in Item-2 is valid and correct or not, if not error will pop up.
- When users click on item 4:
  - Users will be redirected to Sign Up Page
- When users click on item 5:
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

## Checklist
- Email are all white space: The website will reload and display the error message. Example: "Email not allow all are white space".

| Email   | Password | Expectation response               |
|---------|----------|------------------------------------|
| Empty   | Empty    | Ask user to fill in Email          |
| Empty   | Any      | Ask user to fill in Email          |
| Valid   | Empty    | Ask user to fill in Password       |
| Invalid | Invalid  | Announce that Email is invalid     |
| Invalid | Valid    | Announce that Email is invalid     |
| Valid   | Invalid  | Announce that Password is invalid  |
| Valid   | Valid    | Redirect to Main Page              |

- Empty: Leave the field empty.
- Invalid: `Email` or `Password` which not following format. 
- Valid: An right formatted `Email` or `Password`