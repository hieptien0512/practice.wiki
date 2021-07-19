# Summary
Main page of Admin user role after logged in will show all survey info of that admin, you can create new survey, edit or change survey status to open or close.

![mainpageadmin](https://user-images.githubusercontent.com/68257921/126129264-e3a9181f-d152-45c0-84db-29738d09d70d.png)
![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: This page breadcrum
- Item-3: User dropdown label
  - Dropdown show user's name and Logout button
- Item-4: Create new survey button
- Item-5: Survey name href
- Item-6: Status of the survey
- Item-7: Edit survey button
- Item-8: Change survey status or view result button
- Item-9: Overflow scroll
- Item-10: Pagination bar
- Survey List sort by newest time created.

## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 3:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 4:
  - Users will be redirected to Create Survey Page to create new survey.
- When users click on item 5:
  - Users will be redirected to View survey detail page.
- When users click on item 7:
  - If survey status is created, user will be redirected to Edit Survey Page(Edit survey page is coming soon).
  - If survey status is opened/closed , button will be disable.
- When users click on item 8:
  - If survey status is Created, item-6 will be the Open button
  ![openButton](https://user-images.githubusercontent.com/68257921/123930262-c871a400-d9b9-11eb-9e15-14992bb04ec4.png) and system change survey status from created to opened status, admin can only see and click the Open button when survey status is Created.
  - If survey status is Open, item-6 will be the Close button
  ![closeButton](https://user-images.githubusercontent.com/68257921/123930719-35853980-d9ba-11eb-84b5-52686bf4f1d0.png) and system change survey status from open to closed status, admin can only see and click the Close button when survey status is Opened.
  - If survey status is Close, item-6 will be the Result button
  ![resultButton](https://user-images.githubusercontent.com/68257921/123931075-7ed58900-d9ba-11eb-974b-6160f5e2625e.png) and redirect user to Survey Result Page(Result page is coming soon), admin can only see and click the Result button when survey status is Closed.
  - When user click on Open button or Close button:
    - An alert will ask to confirm change survey status. Click cancel for cancel change, click ok for confirm.

 ![alertBox](https://user-images.githubusercontent.com/68257921/123931896-22bf3480-d9bb-11eb-9c32-8500966a74e9.png)
- Item-9 allow you to scrolldown to view more survey if available.
- When users click on item 8 number:
  - User will be redirect to corresponding the page number.
# Technical Specifications

## Parameters of request
* GET /Main_Page_Controller.php
### Request Headers
| Headers      | Variable  |
|--------------|--------|
| cookie        | $_SESSION['login'] | 
* POST /Status_Survey_Controller.php

| Form Data      | Variable  |
|--------------|--------|
| id        | surveyId | 
| status        | surveyStatus | 


## Checklist

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |
|id with user role    | Return to Main Page(User role)               |
|id with admin role    | Return to Main Page(Admin role)               |

## Button status
|Button name| Button status      | Survey status |
|------|-------------|---------------|
|Edit  | Enable      | Created       |
|Edit  | Disable      | Opened/Closed       |
|Close  | Enable      | Opened       |
|Close  | Disable      | Created/Closed       |
|Open  | Enable      | Created       |
|Open  | Disable      | Opened/Closed       |
|Result  | Enable      | Closed       |





