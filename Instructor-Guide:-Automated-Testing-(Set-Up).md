# Automated Testing (Set-Up)

##### Table of Contents:
 - [Initial Setup](#initial-setup)
 - [Test Files](#test-files)
 - [Testers](#testers)
 - [Student-Run Tests](#student-run-tests)
 - [Save](#save)

## Initial Setup
MarkUs's automated testing feature allows student submissions to be tested against code uploaded by the instructor; **without having to go through a development environment**! To set-up automated testing for an assignment, navigate to the "Automated Testing" tab of MarkUs (Assignments -> *specific assignment* -> Settings -> Automated Testing):  
![Automated Testing Navigation](https://user-images.githubusercontent.com/50387112/60984840-5904d480-a30a-11e9-80e9-669062d66558.png)  

In order for the auto-testing feature to be enabled for the assignment, you must first check the "Enable tests for this assignment" checkbox at the top of the page:  
![Enable tests for this assignment](https://user-images.githubusercontent.com/50387112/60985237-1db6d580-a30b-11e9-966d-3f9498822017.png)  

> :spiral_notepad: **NOTE:** This must be done for EACH assignment (ex/ A1, A2, A3, etc.) for which you would like to use the automated testing feature.

> :spiral_notepad: **NOTE:** If the "Enable tests for this assignment" check-box does not show up or is unclickable, contact your system administrator and they may enable the feature for you.

Once this is done you'll be able to interact with most of fields on the page and a new tab will appear to the right of the "Summary" tab named "Test Runs Status" (See the "[Test Runs Status](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Test-Runs-Status)" page for more info) :  
![Test Run Status tab](https://user-images.githubusercontent.com/50387112/60986759-2f4dac80-a30e-11e9-89fe-2134942676ec.png)

## Test Files
The Test Files section is where you will upload all the test scrips for the assignment (ex/ unittest files, pytest files, junit files, etc.). You may also upload any other helper files required to run the tests (ex/ any fixtures, schema definitions, etc.).

To add a file, click on the "Add New File" hyperlink located on the right side of the page:  
![Add New File Autotesting](https://user-images.githubusercontent.com/50387112/61019663-f8f14b00-a368-11e9-9bde-555bbd8b3362.png)  

This will pull up the "Add New File" screen where you will be able to (TODO: INSERT INFO THE LINK IS NOT WORKING FOR ME RIGHT NOW FOR SOME REASON)

Once you have added a file there are a few pieces of info the "Test Files" table will show you:
 - **Filename** - The name of the file that has been uploaded. You may click on the file name to download a copy of the file.
 - **Submitted At** - The time at which the file was last uploaded
 - **Revised By** - The person who last modified the file. Only admins (instructors) may add or delete test files. Graders and students may not.

You may search through all the uploaded files using the "Filter Files" search bar. The search will match all text in the file title (i.e. you can search for the file name or the file extension).

## Testers
The testers section will allow you to configure the settings with which you would like your tests to run. Depending on the language, the tester set-up will be different. Please see the "[Testers](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Testers)" page for more information.

## Student-Run Tests
If you wish to allow students to use the testers you have set up to test their own code, select the "Allow students to run tests" checkbox:  
![Allow students to run tests](https://user-images.githubusercontent.com/50387112/61029666-8c3a7880-a389-11e9-8b15-4a4ba76903e3.png)  

To avoid overloading the testing system during periods of high demand, student access to the testing system is controlled using **test tokens**.
You can customize this feature using the following settings:
 - **Tokens per group** This will allow you to set a limit on the number of times each group may run the test suite. If you wish for there to be no limit click the "Unlimited tokens" checkbox. Running one test costs one token.
> :spiral_notepad: **NOTE:** If students are working in a group then they all share one token pool. For example, if student A and student B are in a group and they are given 8 tokens, they can only run 8 tests total (i.e. if student A tests their submission 6 times, student B can only test the submission 2 more times).

 - **Tokens available on**  This allows you to set the date and time of when you would like the students to begin testing. If you wish for the students to begin testing immediately simply set this field to the current date and time.
> :spiral_notepad: **NOTE:** Students will be allowed to start tests up until the assignment deadline INCLUDING grace token extensions.

 - **Tokens regenerate after** This allows you to set the time it takes for tokens to regenerate. Once a token has been used, it will be unavailable until X hours have passed, at which point the students may use that token to perform another test. (TODO: CHECK WITH MISHA TO SEE IF THIS IS ACTUALLY HOW IT WORKS) If you wish for tokens not to regenerate, select the "Tokens do not regenerate" checkbox.

> :warning: **WARNING** Because of limited server space, it is recommended that instructors configure assignments so that each group has 8 tokens taking 24h to regenerate. If too many groups try testing their submissions at the same time (especially if there are many tests) then it may take a very long time. In addition, some tests may time out - resulting in no meaningful feedback and an automatic test failure for the students.

## Save
Don't forget to hit the save button once you're done to save all the changes you've made!