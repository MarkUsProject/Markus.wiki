# Automated Testing (Running Tests)

##### Table of Contents:
 - [Submissions Table Run](#submissions-table-run)
 - [Test Results Tab](#test-results-tab)
 - [Criterion Auto-Complete](#criterion-auto-complete)

> :warning: **WARNING** Make sure you've correctly set-up your testers and configured the appropriate settings before continuing (See the "[Automated Testing (Set-Up)](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Automated-Testing-(Set-Up))" page for more information)

> :warning: **WARNING** Make sure you've read both "Marking an Assignment" pages before proceeding ([page 1](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment-(Set-Up)), [page 2](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment-(Grading-View)))

## Submissions Table Run
Once the automated testing feature has been enabled, a new clickable box (Run Tests) will appear in the [submissions](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment-(Set-Up)#submissions-table) tab of the appropriate assignment:  
![Run tests Box](https://user-images.githubusercontent.com/50387112/61034614-9e211900-a393-11e9-997c-5cb2063208fb.png)  

**After the submissions have been collected**, you may select however many submissions you'd like and click the "Run Tests" button. Doing so will commence the testing process for the selected submissions. You can check the status of the tests by visiting the "[Test Runs Status](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Test-Runs-Status)" tab of MarkUs.

While the tests are running you should see a green text box appear at the top of the page that will say something like the following:  
![Running Tests Textbox](https://user-images.githubusercontent.com/50387112/61035185-b5143b00-a394-11e9-9c25-18769859e169.png)  

Make sure when refreshing the page, the text box changes to 'Grading can begin" before proceeding:  
![Grading can begin](https://user-images.githubusercontent.com/50387112/61035477-310e8300-a395-11e9-8725-a7ea2db5ca19.png)  

> :spiral_notepad: **NOTE:** The green 'Grading can begin' text box only indicates that you may begin performing actions on the grading view page - the tests may not actually be finished running. Check the "[Test Runs Status](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Test-Runs-Status)" tab to see whether or not the tests have actually finished running.

## Test Results Tab
To view the results of a test, you must first navigate to the "Test Results" tab of the specific assignment you wish to view. From the Submissions tab, click on the name of the group who's assignment you wish to inspect:  
![aaaautotest name](https://user-images.githubusercontent.com/50387112/61077679-ea4c7780-a3ec-11e9-9748-81db90999cc1.png)  

This will bring you to the grading view, where you must now click on the newly added "Test Results" tab:  
![Test Results Tab](https://user-images.githubusercontent.com/50387112/61077825-2ed81300-a3ed-11e9-9773-e0088fa10a4d.png)  

#### Test Results Table
When you first arrive at the test results table you will see a list of all the tests that have been run for the submission:  
![Test Results Table](https://user-images.githubusercontent.com/50387112/61078183-15839680-a3ee-11e9-9de0-f7e5d2d2254d.png)  

 - The **first column** is a small black triangle that allows you to expand the specific test for more information.
 - The **second column** gives the date and time of when the specific test was run.
 - The **third column** tells you who run the test (right now only the admin and students can run tests - graders may not)
 - The **fourth column** gives the status of the test. If the test has finished running, then it will say "complete" (See the [Test Runs Status](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Test-Runs-Status) page for more information on different statuses).

If you click on the black triangle for a test and then once more for a test grouping, it will open up a nested subtable containing more information:  
![Test Results SubTable](https://user-images.githubusercontent.com/50387112/61080270-ae1c1580-a3f2-11e9-8322-0ab7cee8576c.png)

 - **Test Name** - The name of the test grouping will be in the white box (in the above example the grouping name is "Group 1"). Underneath this will be a list of all the tests that were run in the group. Each box contains information on what file the test came from (ex/ test2.py), the name of the test (ex/ test2.test_passes), and any comments that go with the test (ex/ "(This test should pass)" ).
 - **Output** - If a test fails, a brief trace back will be returned in this column (the amount of detail included in the trace back may be modified - see the "[Testers](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Testers)" page for more information.
 - **Status** - Let's the user know if the test has passed or failed.
 - **Mark** The white box at the top will give the total number of tests passed in the current group. Underneath will either be a 1 (for a pass) or a 0 (for a fail) for each individual test. You are not currently able to modify these values.
 - **Out of** The white box at the top will list the total number of tests in the group. Underneath will be a listed a 1 for each test (as they each count as 1 test)

## Criterion Auto-Complete
If a criterion for a test grouping is specified in the "[Testers](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Testers)" section, the result will appear in the "[Marks](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment-(Grading-View)#marks)" tab of the grading view.

For example, in the following image the submission has passed 1 out of 3 of the "Group 2" tests:  
![Test Results Marks](https://user-images.githubusercontent.com/50387112/61082029-a1012580-a3f6-11e9-92a0-b55fa7b6f52a.png)  
Since the "Group 2" testing group was set up to have a mark out of 6, MarkUs converts the 1/3 tests passed to a mark out of 6 and prints the result in the "Marks" section:  
![Group 2 tests result](https://user-images.githubusercontent.com/50387112/61082563-b9257480-a3f7-11e9-8a66-e25b50e1acf9.png)  
MarkUs will convert all results to improper fractions with a precision of 2 decimal places in the numerator (ex/ 2/9 tests passed will be represented as 1.33/6 if the criterion requires a mark out of 6).

> :spiral_notepad: **NOTE:** A test group must be linked to a criterion in the "[Testers](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Testers)" section however the criterion must first be made and saved in the "[Marking Schemes](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-Up-a-Marking-Scheme#criterion-types)" section.