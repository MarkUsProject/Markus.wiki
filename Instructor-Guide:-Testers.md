# Testers

This page provides details on how to set up the different types of testers that MarkUs provides. Click on the language your assignment is using for information on how to configure its specific tester fields. 

##### Table of Contents:
 - [Initial Set-Up](#initial-set-up)
     -[Test Groups](#test-groups)
 - [Shared Fields](#shared-fields)
 - [Tester Types](#tester-types)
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

## Shared Fields
This section lists all the fields that are common to all testers:
 - **Test group name:** The name that will be displayed in the Test Name column of the Test Results tab. This is the field you'll be able to expand in the results section to see if the tests in the group have passed or failed.  

![Test Group Name](https://user-images.githubusercontent.com/50387112/61885911-ac5f5100-aecc-11e9-93da-033dfa822bc0.png)  

 - **Display output:***: There are three options in this field:
     1. instructors: The results of this test group are only available to be seen by instructors (and graders).
     2. instructors_and_student_tests: The results of this test group are available to be seen by instructors, graders and students when they are testing their code.
     3. instructors_and_students: The results of this test group are available to be seen by instructors, graders and students (for the students they will only be able to see the results after they have submit their code). 
MISHA IS CHANGING THIS TODAY SO HE'LL SEND ME THE NEW INFO ONCE HE"S DONE  

![Display output](https://user-images.githubusercontent.com/50387112/61886066-ff390880-aecc-11e9-948a-708fcc6a1365.png)  

 - **Criterion:** If a [criterion](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-Up-a-Marking-Scheme#criterion-types) has been created and you'd like to link it to a test, you may select the specific criterion here. Leave this field blank if you do not wish to use a criterion.
> :spiral_notepad: **NOTE:** Only 1 criterion may be selected per test group.  

![Criterion Drop Down](https://user-images.githubusercontent.com/50387112/61886388-a027c380-aecd-11e9-9a7f-4d192a80bd58.png)   

 - **Test Files:** Select the files you'd like to run in this test group. Any file uploaded to the "[Test Files](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Automated-Testing-(Set-Up)#test-files)" section will be accessible in this field. If multiple files need to be selected hold down the "Ctrl" button and click on as many files as you need.
> :spiral_notepad: **NOTE:** MarkUs runs ALL the tests specified in a file if selected. If you wish to have tests in a separate group, you must put them in a separate file.  

![Test Files](https://user-images.githubusercontent.com/50387112/61886638-12000d00-aece-11e9-972b-85ff414847d1.png)  
 
 - **Category:** Select the accounts you wish to be allowed to run this test group. If you wish for both students and yourself (admin) to be able to run tests in this group, hold down the "Ctrl" button and click on both the "admin" and "student" lines.
> :spiral_notepad: **NOTE:** At this time, tests are not allowed to be run by grader accounts. Graders may see test results while they are marking however they cannot initiate tests.  

![Category](https://user-images.githubusercontent.com/50387112/61886806-61ded400-aece-11e9-81dc-e9623973e988.png)  

 - **Timeout:*** The amount of time (in seconds) before the tester will time out and halt all tests.
> :spiral_notepad: **NOTE:** If the students run a test that times out, they will automatically fail EVERY TEST.  

![Timeout](https://user-images.githubusercontent.com/50387112/61886922-96eb2680-aece-11e9-8dd9-6296a65e0c55.png)  

 - **Feedback File:** The name of the output file. Avoid naming this the same thing as a test file to prevent confusion. If a feedback file is specified you will be given two more options:
      - "Add feedback file to repo:" Allows you to add the output file to the student's repository.
      - "Upload feedback file for grading:" Uploads the feedback file to the student's submission for that assignment. The student, admin and grader will be able to view and download the file from the "Submissions" tab.  

![Feedback File](https://user-images.githubusercontent.com/50387112/61887016-c863f200-aece-11e9-8a12-ffa6c5a525c3.png)  

## Tester Types
### Python
 - **Python version***: When you select a Python tester, you will be asked to specify a Python version. MarkUs currently supports Python 3.7 and Python 3.6.  

![Python Version](https://user-images.githubusercontent.com/50387112/61888701-00206900-aed2-11e9-8012-80882fa82d8f.png)  

 - **Package requirements:** In this section you must specify the appropriate PIP package. Use a space to separate different packages. (ASK MISHA ABOUT THIS)  

![Package Requirements](https://user-images.githubusercontent.com/50387112/61888778-23e3af00-aed2-11e9-8f9d-152343bd7dc3.png)  

 - **Test runner:*** Allows you to select your unit testing framework (MarkUs currently supports pytest or unittest).  

![Test Runner](https://user-images.githubusercontent.com/50387112/61888864-52fa2080-aed2-11e9-82b7-4397b09c217e.png)  

 - **Output verbosity:** Allows you to select how much information is displayed in the "Output" column of the test results section. Different verbosities will be able to be selected depending on the specified unit test. Please see the appropriate API for more information on output verbosity.  

![Output Verbosity](https://user-images.githubusercontent.com/50387112/61889067-c2701000-aed2-11e9-9807-644b935f11a1.png)

### Java
No special fields are required for this tester type. :)

### Racket
In Racket, each test file must be added separately with the appropriate test suite name specified underneath:  
![Racket Test](https://user-images.githubusercontent.com/50387112/61889834-26470880-aed4-11e9-836d-fc396932f395.png)  

To add another test file simply click on the green plus icon below the Test files* section (red square). To delete a test file, click on the red x located to the right of the file you wish to delete (purple square).  

![Racket Test Add and Delete](https://user-images.githubusercontent.com/50387112/61890053-a9685e80-aed4-11e9-9ed8-5797dca5879b.png) 

### PyTa
THIS IS STILL BEING DEVELOPED?

### Haskell
 - **Per-test timeout:*** This section allows you to specify how much time the checker should spend on each test before it times out.  

![Per-test timeout](https://user-images.githubusercontent.com/50387112/61890389-5fcc4380-aed5-11e9-9441-0ea317d76378.png)  

 - **Number of test cases (Quick Check):*** This section