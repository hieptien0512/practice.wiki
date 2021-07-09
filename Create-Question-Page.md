# Summary
Create Question Page is where Admin going to create question and choice for the survey that they already input on the create survey page.
![createQuestion](https://user-images.githubusercontent.com/68257921/124925831-0f4d4280-e027-11eb-9168-5ad62e206f91.png)

## Item List
- Item-1: Logo Survey Tool
- Item-2, 3: Back page item
- Item-4: This page item
- Item-5: User dropdown label
  - Dropdown show user's name and Logout button- Item-4: Phone Number Field

![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)

- Item-6: Survey name Field(Disabled)
- Item-7: Survey description field(Disabled)
- Item-8: Question card
- Item-9: Delete question button
- Item-10: Question content field
- Item-11: Choice content field
- Item-12: Delete choice button
- Item-13: Add choice button
- Item-14: Error show
- Item-15: Add new question button
- Item-16: Save survey button


## Operations
- When users click on item 1:
  - Users will be redirected to Main Page
- When users click on item 2,3:
  - Users will be redirected to back page(Main page and create survey page is the back page of this page)
- When users click on item 5:
  - A dropdown will show user's name and Logout button.

  ![dropdown](https://user-images.githubusercontent.com/68257921/123752375-ecae8180-d8e2-11eb-818f-81efe179ad8b.png)
  - When user click on logout button:
    - User will be log out and redirect to Sign In page.
- When users click on item 9:
  - Item-8 will be remove.
- When users click on item 12:
  - That choice will be remove (Cannot delete last choice, each question must have 1 choice least).

  ![alert](https://user-images.githubusercontent.com/68257921/125009334-941f7700-e08e-11eb-9155-57016b0521c5.png)
- When users click on item 13:
  - Create more choice(item-11 and item-12) in that question card.
- When users click on item 15:
  - Create new question card(item-8)

  ![card](https://user-images.githubusercontent.com/68257921/125009122-1ce9e300-e08e-11eb-8ed3-115a0a0a51db.png)
- When users click on item 16:
  - System will check all input field and [Return](https://github.com/hieptien0512/practice/wiki/Create-Question-Page#returns), if not [Throws](https://github.com/hieptien0512/practice/wiki/Create-Question-Page#throws) and Item-5 will show the error.


# Technical Specifications

## Parameters of request
* GET /controller/Input_Question_Controller.php?surveyId=
* POST /controller/Input_Question_Controller.php?surveyId=

| Change type | Parameters | Value  | Note                 |
|-------------|------------|--------|----------------------|
| Add         | question      | String | Question content        |
| Add         | choice   | String | choice content     |

# Returns
- New survey with question and choice inserted to DB and redirect user to main page

## Throws
- Error-1: Returns the error message if Question content or choice content is blank.

 Parameters | Value  | Note                 |
 -----------|--------|----------------------|
 message    | String | "Invalid question or choice"   |

## Checklist
|$_GET['surveyId']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to Create survey page             |
|Invalid    | Return to Create survey page             |

-Invalid: surveyId not exist or not belong to the user that logged in.

|$_SESSION['login']| Expectation response      |
|---------|------------------------------------|
|Empty    | Return to login page               |

|$_SESSION['login']->is_admin| Expectation response      |
|---------|------------------------------------|
|0    | Return to Main Page(User role)               |
|1    | Display create question page               |

## Button status
|Item| Button status      | Case |
|------|-------------|---------------|
|Item-12  | Enable      | Number of choice for each question more than 1       |

