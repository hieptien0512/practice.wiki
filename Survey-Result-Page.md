# Summary
Survey result page is where user and admin view survey result after complete survey or close survey.
![surveyResult](https://user-images.githubusercontent.com/68257921/126299089-9dd33577-5553-48e7-96d4-f071de4b2544.png)
![surveyResult](https://user-images.githubusercontent.com/68257921/126299521-cd040bd8-c6a8-4514-9087-fc1bf5a54c34.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: Back page item
- Item-3: This page item
- Item-4: User dropdown label
  - Dropdown show user's name and Logout button- Item-4: Phone Number Field

![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

- Item-5: Survey name Field(Disabled)
- Item-6: Survey description field(Disabled)
- Item-7: Question card
- Item-8: Pie chart
- Item-9: Choice content note for pie chart
- Item-10: Return home button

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
- When users click on item 10:
  - Redirect user to home page.


# Technical Specifications

## Parameters of request
* GET /controller/Start_Survey_Controller.php?surveyId=

# Returns
- Return all question, choice in survey and pie chart show percent of each choice been choosen by user.

## Checklist
|$_GET['surveyId']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to Main page           |
|Invalid    | Return to Main page            |
|Valid but not done    | Return to Start Survey Page            |

-Invalid: surveyId not exist or user already done the survey or the survey status is just created.

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |


