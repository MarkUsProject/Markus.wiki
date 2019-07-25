# Test Runs Status

##### Table of Contents:
 - [Initial Visit](#initial-visit)
 - [Test Runs Status Table](#test-runs-status-table)

## Initial Visit
The "Test Runs Status" page gives the instructor an overview of all the tests that have been run or are currently running for an assignment. To get to the "Test Runs Status" page, click on the "Assignments" tab of MarkUs, then on your specific assignment and then finally on the "Test Runs Status" tab:  
![Navigate to Test Runs Status](https://user-images.githubusercontent.com/50387112/61901348-8f874580-aeed-11e9-8381-0f6a271736e5.png)  

Once here, if no tests have been run yet, you should simply see an empty table:  
![Empty Table](https://user-images.githubusercontent.com/50387112/61901810-a11d1d00-aeee-11e9-80e3-027722fdbe7d.png)  

> :spiral_notepad: **NOTE:** In order for the "Test Runs Status" tab to be visible, the "Enable tests for this assignment" check box must have been checked off in the "[Automated Testing](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Automated-Testing-(Set-Up)#initial-setup)" section of MarkUs for the specific assignment. 

## Test Runs Status Table
The Test Runs Status Table will give you all the information you need about the tests being run for this assignment:  
![Test Runs Status Table](https://user-images.githubusercontent.com/50387112/61902859-1d186480-aef1-11e9-9c2d-8fb3504e9ee7.png)  

 - **Started:** This column will tell you the date and time when the test was initially started.
 - **Group name:** This column will tell you the name of the group who's test was run. If a batch of tests was run, it will tell you how many groups in the batch. When the batch is expanded it will show the individual group names. Clicking on an individual group's hyperlink will take you to their [grading view.](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment-(Grading-View)#marking-an-assignment-grading-view)  
 - **Status:** There are 5 different statuses that may appear in this column:  
     **1. complete:** this means the test has been competed without any issue (note: the submissions may not have passed all the tests but all the tests have been run without errors).  
     **2. in progress:** this means that the test is still being run. Refresh the page in a little bit and it may have finished.  
     **3. X/Y Completed** this means that X tests in the batch of Y tests have been completed (analogous to in progress for a single test).  
     **4. Y/Y Completed** this means that all the tests in the batch have finished. Click on the row to view all the tests in the batch so you may examine each individual status.  
     **5. problems** this means that there was a problem running the test and that it has been aborted.  
 - **Estimated Remaining Time:** This column will tell you how much time is estimated for the remaining test(s) to take (row only).  
 - **Actions** This column will allow you to either stop the batch of tests or the single test by clicking on the hyperlink.

# TODO
 - [ ] Haven't been able to get the "stop batch" action to do anything meaningful.
 - [ ] Is there a way to see what problems there are?