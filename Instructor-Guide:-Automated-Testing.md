# Automated Testing

##### Table of Contents:
 - [Initial Setup](#initial-setup)
 - [Test Files](#test-files)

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
The Test Files section is where you will upload the test scrips for the assignment (ex/ unittest files, pytest files, junit files, etc.). You may also upload any other helped files required to run the tests (ex/ any fixtures, schema definition, etc.) in this section. To add a file, 