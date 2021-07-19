# Summary
Main page of Normal user role after logged in will show all survey with status open and close, you can start doing the opened survey or view result of closed survey(Survey status changed by admin role, normal user role can only do survey and view survey result).

![mainpageUser](https://user-images.githubusercontent.com/68257921/126131273-b5bf504f-4316-4e51-95c1-e445ed6325ce.png)
![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: Breadcrum
- Item-3: User dropdown label
  - Dropdown show user's name and Logout button
- Item-4: Start/Result survey button
- Item-5: Pagination will redirect user to the corresponding page number.
- Survey List sort by time created.

## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 3:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 4:
  - If survey status is Opened, item-3 will be the Start button ![startButton](https://user-images.githubusercontent.com/68257921/124054809-fb18ac80-da4c-11eb-8efb-4f0eb841aff6.png) and users will be redirected to Start Survey Page for start doing opened survey.[Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(User-Role)#button-status)
    - When user click Start button, system will check if that user already done the survey, redirect user to survey result page(Result page is coming soon), if not redirect to Start survey page.
  - If survey status is Closed, item-3 will be the Result button ![resultButton](https://user-images.githubusercontent.com/68257921/124054980-4632bf80-da4d-11eb-9e11-b0f215c6fe39.png) and users will be redirected to Survey Result Page for viewing survey result(Result view page is coming soon).[Button status](https://github.com/hieptien0512/practice/wiki/Main-Page(User-Role)#button-status)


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

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|id with user role    | Load Main Page(User role)               |
|id with admin role    | Load Main Page(Admin role)               |

## Button status
|Button name| Button status      | Survey status |
|------|-------------|---------------|
|Start  | Enable      | Opened       |
|Start  | Disable      | Closed       |
|Result  | Enable      | Closed       |
|Result  | Disable      | Opened      |





