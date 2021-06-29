### Building a library of questions within the project that can be accessed when creating competitions is the goal of this model.

It can be accessed through the control Panel `www.domain.com/controlpanel/problems`

This page can be accessed only for accounts with admin and manager privileges.

**basic operations**

* Create a new question and add it to the library.
> name for question

> Brief description

> Question file in PDF format

> Weight the question in points (difficulty level)

* Edit existing questions.
* Activate and deactivate the question, as the questions cannot be deleted, but they can be hidden from the library.


**When creating questions, the question is not added to the library until after adding at least one test case**

**Auto-judging system depends on test cases!**

Judging is done in whether the solution presented in this question is correct on the experience of variable inputs and measuring their conformity with the expected outputs. Please note that in order for the question to be counted in the library, it must contain at least one test case. Also, the time required to carry out each test must be determined separately, so that the solution does not fall into not end loop problem. Finally, it should be noted that the time for executing all tests does not exceed a minute (60 seconds) in line with the HTTP Request waiting time, So that the request is not stopped before the tests are finished, and this can be changed from the PHP.ini settings, but we do not recommend that.

For each question there are test case that can be added, modified and deleted through `www.domain.com/controlpanel/problems/testcase/{problemid}`

**The following must be provided when adding a test case**

> input

> expected output (It is based on the previous inputs that the presented solution is expected to show)

> Estimated time to complete the test case

When setting a test or more, the question can be used in competitions.
