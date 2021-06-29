# Summary
Main page of Normal user role after logged in will show all survey with status open and close, you can start doing the opened survey or view result of closed survey(Survey status changed by admin role, normal user role can only do survey and view survey result).

![mainpageUser](https://user-images.githubusercontent.com/68257921/123772188-d827b480-d8f5-11eb-99d7-db6d0bb78aa0.png)
![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: User dropdown label
  - Dropdown show user's name and Logout button
- Item-3: Start survey button
- Item-4: Survey result button

## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 2:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 3:
  - Users will be redirected to Start Survey Page for start doing opened survey.[Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(User-Role)#button-status)
- When users click on item 4:
  - Users will be redirected to Survey Result Page for view survey result after survey is close.[Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(User-Role)#button-status)

# Technical Specifications

## Parameters of request
* GET /Main_Page_Controller.php
### Request Headers
| Headers      | Variable  |
|--------------|--------|
| cookie        | $_SESSION['login'] | 

## Checklist

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|0    | Load Main Page(User role)               |
|1    | Load Main Page(Admin role)               |

## Button status
|Button name| Button status      | Survey status |
|------|-------------|---------------|
|Start  | Enable      | Open       |
|Start  | Disable      | Close       |
|Result  | Enable      | Close       |
|Result  | Disable      | Open      |





