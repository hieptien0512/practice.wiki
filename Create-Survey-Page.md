# Summary
Create Survey Page is where Admin going to create new survey by fill out name of the survey and description of the survey.

![createSurvey](https://user-images.githubusercontent.com/68257921/124922072-55080c00-e023-11eb-8f3b-7ee0fe6dd6dd.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: Back page item
- Item-3: This page item
- Item-4: User dropdown label
  - Dropdown show user's name and Logout button- Item-4: Phone Number Field

![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

- Item-5: Survey name Field
- Item-6: Survey description field
- Item-7: Error show 
- Item-8: Save button

## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 2:
  - Users will be redirected to back page(Main page is the back page of this page)
- When users click on item 4:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 8:
  - Item-5, 6: system check if valid format [Return](https://github.com/hieptien0512/practice/wiki/Create-Survey-Page#returns), if not [Throws](https://github.com/hieptien0512/practice/wiki/Create-Survey-Page#throws) and Item-5 will show the error.

# Technical Specifications

## Parameters of request
* GET /controller/Input_Survey_Controller.php
* POST /controller/Input_Survey_Controller.php

| Change type | Parameters | Value  | Note                 |
|-------------|------------|--------|----------------------|
| Add         | name      | String | Name of survey        |
| Add         | description   | String | Description of survey     |

# Returns
- Redirect user to Create Question Page

## Throws
- Error-1: Returns the error message if survey name or description is blank.

 Parameters | Value  | Note                 |
 -----------|--------|----------------------|
 message    | String | "Invalid survey name or description"   |

## Checklist

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|0    | Return to Main Page(User role)               |
|1    | Display create survey page               |
