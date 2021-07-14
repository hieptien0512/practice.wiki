# Summary
Start survey page is where user can start to answer all question in that survey to finish that that survey.
![createQuestion](https://user-images.githubusercontent.com/68257921/125560137-6bf45c97-a29a-4805-a5b7-bd82e6f0ff85.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2: Back page item
- Item-3: This page item
- Item-4: User dropdown label
  - Dropdown show user's name and Logout button- Item-4: Phone Number Field

![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

- Item-5: Survey name Field(Disabled)
- Item-6: Survey description field(Disabled)
- Item-7, 10: Question card
- Item-8: Question content display
- Item-9: Choice content field(circle check box is single choice)
- Item-11: Choice content field(square check box is multiple choice)
- Item-12: Save answers button
- Item-13: Error show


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
  - User only can choose 1 choice in single choice list.
- When users click on item 11:
  - User only can choose multiple choice in multiple choice list.

- When users click on item 12:
  - System will check if all question has been answered and [Return](https://github.com/hieptien0512/practice/wiki/Create-Question-Page#returns), if not [Throws](https://github.com/hieptien0512/practice/wiki/Create-Question-Page#throws) and Item-13 will show the error.

  ![errorShow](https://user-images.githubusercontent.com/68257921/125560729-43c098d5-32e9-401c-a58e-ffd347a3d496.png)
  ![errorShow](https://user-images.githubusercontent.com/68257921/125560842-eba87b29-fbdf-4ad2-83ed-6ee14eb09f17.png)



# Technical Specifications

## Parameters of request
* GET /controller/Start_Survey_Controller.php?surveyId=
* POST /controller/Start_Survey_Controller.php?surveyId=

| Change type | Parameters | Value  | Note                 |
|-------------|------------|--------|----------------------|
| Add         | questionId      | int | ID ofQuestion        |
| Add         | choiceId   | int | Id of choice     |

# Returns
- All answer for survey inserted in to DB and redirect user to main page.

## Throws
- Error-1: Returns the error message if any question not answered

 Parameters | Value  | Note                 |
 -----------|--------|----------------------|
 message    | String | "Please answer all question"   |

## Checklist
|$_GET['surveyId']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to Main page           |
|Invalid    | Return to Main page            |

-Invalid: surveyId not exist or survey status is created or closed

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |
|1    | Return to Main Page(Admin role)               |
|0    | Display start survey page               |


