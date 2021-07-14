# Summary
View survey page is where admin view survey detail after create survey or want to view that survey again but cannot edit it.
![viewSurvey](https://user-images.githubusercontent.com/68257921/125574266-fe3627f7-fa39-43e7-bd25-9f8a032c6f48.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: Back page item
- Item-3: This page item
- Item-4: User dropdown label
  - Dropdown show user's name and Logout button- Item-4: Phone Number Field

![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

- Item-5: Survey name Field(Disabled)
- Item-6: Survey description field(Disabled)
- Item-7, 8: Question card
- Item-9: Question content and choice content display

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
- When users click on item 9:
  - User will be redirect to main page


# Technical Specifications

## Parameters of request
* GET /controller/View_Survey_Controller.php?surveyId=
* POST /controller/View_Survey_Controller.php?surveyId=

# Returns
- Survey detail with question and choice from DB

## Checklist
|$_GET['surveyId']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to Main page           |
|Invalid    | Return to Main page            |

-Invalid: surveyId not exist or surveyId not belong to that admin.

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |
|0    | Return to Main Page(User role)               |
|1    | Display start survey page               |


