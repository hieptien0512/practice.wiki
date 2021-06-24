# Summary
Sign Up Page is the page where new users can register a new account to use Survey Tool services.

![signuppage](https://user-images.githubusercontent.com/68257921/123033903-bf5d6180-d412-11eb-913c-71767f3ca42a.png)

## Item List
- Item-1: Email Field
- Item-2: Password Field
- Item-3: Name Field
- Item-4: Phone Number Field
- Item-5: Sign Up Button
- Item-6: Logo  Tool

## Operations
- When users access this page:
  - Users fill in four fields `Email`, `Password`, `Name`, `Phone`.
- When users click on item 5:
  - Item-1-Error: The system checks if the `Email` in Item-1 valid or not, if not error will pop up.
  - Item-2-Error: The system checks if the `Password` in Item-2 has been entered meets the requirements or not, if not error will pop up.
  - Item-3-Error: The system checks if the `Name` in Item-3 has been entered or not, if not error will pop up.
  - Item-4-Error: The system checks if the `Phone` in Item-4 has been entered and meets the requirements or not, if not error will pop up.
- When users click on item 6:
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

## Restriction
* Phone Number Field: all characters are numbers and are 10 in length.
* Name Field: is required and the max length is 40.
* Name, phone and email cannot be all white space.
## Checklist
* Email field: must be a valid email (example: abc@example.com), is required and the max length is 40.
* Invalid email: The website will reload and display the message: "Invalid email".
* Duplicate registration email: The website will reload and display the message: "Duplicate email!".
* Password Field: must be between 6 and 50 characters, is required.
* Password too short: The website will reload and display the message: "Password must be 6 character at least".
* Password too long: The website will reload and display the message: "Password must be 50 character at max".
* Invalid phone number: The website will reload and display the message: "Phone number must be 10 number".
* Blank in any field: The website will reload and display the error message. Example: "Email is empty".
* Name phone or email are all white space: The website will reload and display the error message. Example: "Name cannot be all white space".

