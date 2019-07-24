# Testers

This page provides details on how to set up the different types of testers that MarkUs provides. Click on the language your assignment is using for information on how to configure its specific tester fields. 

##### Table of Contents:
 - [Initial Set-Up](#initial-set-up)
     -[Test Groups](#test-groups)
 - [Tester Types](#tester-types)
     - [Shared Fields](#shared-fields)
     - [Python](#python)
     - [Java](#java)
     - [Racket](#racket)
     - [PyTa](#pyta)
     - [Haskell](#haskell)
     - [SQL](#sql)
     - [JDBC](#jdbc)
     - [Custom](#custom)

## Initial Set-Up
To use any tester, you must first specify the language you'd like it to use. To do this, click on the drop down menu located to the right of the "Tester Type*" text:  
![Tester Type Pre Drop Down](https://user-images.githubusercontent.com/50387112/61485501-52600800-a96f-11e9-8188-f0add5582f59.png)  

This will open up a list of languages currently supported by MarkUs:  
![Tester Type Drop Down](https://user-images.githubusercontent.com/50387112/61485331-dcf43780-a96e-11e9-8c43-888eb1dba6c4.png)  

Click on the language your assignment will be using to open the appropriate tester type. If the assignment requires **multiple languages** and you wish to run tests in all of them, you will need a new tester for each new language. To add a new tester make sure you click on the green plus icon **AT THE BOTTOM OF THE TESTERS SECTION** and not the one for Test Groups:  
![Tester Type This One](https://user-images.githubusercontent.com/50387112/61485855-2bee9c80-a970-11e9-8bcd-82160f4a01e4.png)  

You may order the testers using the green up and down arrow buttons located on the right side of the page. You may delete a tester by selecting the red X located beside the green up and down arrows:  
![Testers Up Down Delete](https://user-images.githubusercontent.com/50387112/61486120-ba631e00-a970-11e9-8921-230a82de5101.png)  

### Test Groups
Once you've specified a tester language, you may create a test group. Test groups allow you to group together tests that you'd like to run on the submitted code. For example, you may wish to have a different test group for each question of an assignment or a different group for each feature of a project. You may add as many test groups as you'd like onto each tester.

When you're ready to add a test group, click on the green plus button under the "Test Groups*" section of your specific tester type:  
![Test Group Add](https://user-images.githubusercontent.com/50387112/61487657-78d47200-a974-11e9-8c3c-3b94665a1ec7.png)  

## Tester Types
### Shared Fields
This section lists all the fields that are common to all testers:
 - **Test group name:** The name that will be displayed in the Test Name column of the Test Results tab. This is the field you'll be able to expand in the results section to see if the tests in the group have passed or failed. 
 - **Display output***: There are three options in this field
     1. instructors: The results of this test group are only available to be seen by instructors (and graders).
     2. instructors_and_student_tests: The results of this test group are available to be seen by instructors, graders and students when they are testing their code.
     3. instructors_and_students: The results of this test group are available to be seen by instructors, graders and students (for the students they will only be able to see the results after they have submit their code). 

### Python
 - **Python version***: When you select a Python tester, you will be asked to specify a Python version. MarkUs currently supports Python 3.7 and Python 3.6.
 - **Package requirements:** In this section you must specify the appropriate PIP package. Use a space to separate different packages. (ASK MISHA ABOUT THIS)