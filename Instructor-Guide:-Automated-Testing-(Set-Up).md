# Automated Testing (Set-Up)

##### Table of Contents:
 - [Initial Setup](#initial-setup)
 - [Test Files](#test-files)
 - [Testers](#testers)

## Initial Setup
MarkUs's automated testing feature allows student submissions to be tested against code uploaded by the instructor; **without having to go through a development environment**! To enable automated testing for an assignment, navigate to the "Automated Testing" tab of MarkUs (Assignments -> *specific assignment* -> Settings -> Automated Testing):  
![Automated Testing Navigation](https://user-images.githubusercontent.com/50387112/60984840-5904d480-a30a-11e9-80e9-669062d66558.png)  

In order for the auto-testing feature to be enabled for the assignment, you must fist check the "Enable tests for this assignment" checkbox at the top of the page:  
![Enable tests for this assignment](https://user-images.githubusercontent.com/50387112/60985237-1db6d580-a30b-11e9-966d-3f9498822017.png)  

> :spiral_notepad: **NOTE:** This must be done for EACH assignment (ex/ A1, A2, A3, etc.) for which you would like to use the automated testing feature.

> :spiral_notepad: **NOTE:** If the "Enable tests for this assignment" check-box does not show up or is unclickable, contact your system administrator and they may enable the feature for you.

Once this is done you'll be able to interact with most of fields on the page and a new tab will appear to the right of the "Summary" tab named "Test Runs Status" (See the "Test Runs Status" page for more info) :  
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

You may search through all the uploaded files using the "Filter Files" search bar. The search will match all text (i.e. you can search for the file name or the file extension).

## Testers
