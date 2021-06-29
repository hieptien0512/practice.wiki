# Summary
Main page of Admin user role after logged in will show all survey info of that admin, you can create new survey, edit or change survey status to open or close.

![mainpageadmin](https://user-images.githubusercontent.com/68257921/123749501-b4f20a80-d8df-11eb-809d-036901db13ae.png)
![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: User dropdown label
  - Dropdown show user's name and Logout button
- Item-3: Create new survey button
- Item-4: Name of the survey
- Item-5: Edit survey button
- Item-6: Close survey button
- Item-7: Open survey button
- Item-8: Overflow scroll

## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 2:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 3:
  - Users will be redirected to Create Survey Page for create new survey.
- When users click on item 4:
  - If survey status is created or open, user will be redirected to view survey page.
  - If survey status is close , user will be redirected to Survey result page.
- When users click on item 5:
  - Users will be redirected to Edit Survey Page([Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(Admin-role)#button-status)).
- When users click on item 6:
  - Users will change the survey status from open to close([Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(Admin-role)#button-status)).
- When users click on item 7:
  - Users will change the survey status from created to open([Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(Admin-role)#button-status)).

# Technical Specifications

## Parameters of request
* GET /Main_Page_Controller.php
### Request Headers
| Headers      | Variable  |
|--------------|--------|
| cookie        | $_SESSION['login'] | 
* POST /Close_Survey_Controller.php=?id

| Headers      | Variable  |
|--------------|--------|
| cookie        | $_SESSION['login'] | 

* POST /Open_Survey_Controller.php=?id

| Headers      | Variable  |
|--------------|--------|
| cookie        | $_SESSION['login'] | 

## Checklist

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|0    | Return to Main Page(User role)               |
|1    | Load Main Page(Admin role)               |

## Button status
|Button name| Button status      | Survey status |
|------|-------------|---------------|
|Edit  | Enable      | Created       |
|Edit  | Disable      | Open/Close       |
|Close  | Enable      | Open       |
|Close  | Disable      | Created/Close       |
|Open  | Enable      | Created       |
|Open  | Disable      | open/Close       |




