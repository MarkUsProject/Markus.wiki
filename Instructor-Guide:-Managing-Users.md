# Managing Users

## Table of Contents
 - [Student Accounts](#student-accounts)
     - [New Student Account](#new-student-account)
     - [Grace Credits](#grace-credits)
     - [Other Actions](#other-actions)
 - [Grader Accounts](#grader-accounts)
 - [Sections](#sections)
 - [Admin Accounts](#admin-accounts)


## Student Accounts
When you're first given a course on MarkUs, the list of students enrolled should come prepopulated. If this is not the case, contact your system administrator and they should be able to do that for you. However, if you need to add a new student you may still do so.  

### New Student Account
To add a new student, navigate to the Students tab of MarkUs (Users - > Students)  
![Students](https://user-images.githubusercontent.com/50387112/62732302-03e3dd80-b9f2-11e9-9012-3190fe952507.png)  

Once here, you will see a table with all the students listed for your course. The table will give you all the student's basic information as well as the number of grace credits they have left and whether or not they are Active or Inactive.  

To add a new student click on the "Add a student" hyperlink at the top right hand corner of the page:  
![Add a student](https://user-images.githubusercontent.com/50387112/62732527-8e2c4180-b9f2-11e9-88ee-c82dcea83ea3.png)  

This will bring up the "Add a Student" page:  
![Add a student page](https://user-images.githubusercontent.com/50387112/62732653-e8c59d80-b9f2-11e9-9955-ebf1adaa14e0.png)  

The page contains the following fields to be filled out:   
 **- User Name:** The student's username (usually their UTORid).  
 **- Last Name:** The student's last name.  
 **- First Name:** The student's first name.  
 **- Email:** The student's email address.  
 **- ID number:** The student's student number.  
 **- Grace Credits:** The number of grace credits you'd like the student to have (if you'd like them to have none or are not using grace credits enter 0).  
 **- Section:** The lecture section the student is in (you may also create a new section from here).  

> :spiral_notepad: **NOTE:** The only required sections are User Name, Last Name, First Name and Grace Credits.

Once you've filled out the required fields, don't forget to hit save to create your student account!

If you wish to modify a student account that has already been created, click on the "Edit" hyperlink and you will be brought to the student's "Edit a Student" page (same as "Add a Student").  

![Edit Action](https://user-images.githubusercontent.com/50387112/62734654-7efbc280-b9f7-11e9-95ef-1ff0d3b68b8b.png)

### Grace Credits
It is in the student section where you are also able to add or deduct grace credits from a student (or group). MarkUs will deduct grace credits automatically if a student or a group submits an assignment late however, if you need to modify totals for whatever reason you may do so here.  

To modify the number of grace credits a student has, select the student's check box from the left hand side of the page. If you need to modify a group's total, make sure you select all the students in the group. Then, make sure you have the "Give grace credits" action selected from the drop down menu:   
![Give grace credits](https://user-images.githubusercontent.com/50387112/62733696-24616700-b9f5-11e9-9948-35221f4038b0.png)  

You may input the number of grace credits you'd like to add to the student's total. **You may enter a negative number to take away grace credits from a student.** Even if a student already has the max number of grace credits (ex/ 5/5) you may still give them more (the numerator and denominator will simply both increase).  

A count of the number of grace credits a student has left can be seen in the "Grace Credits" column of the Students table:  
![Grace Credits](https://user-images.githubusercontent.com/50387112/62734136-414a6a00-b9f6-11e9-9f57-9a4e616c813c.png)  


### Other Actions
Three actions other than assigning grace credits may be performed from the drop down menu:  
 **- Add to section**: This allows you to add the selected student(s) to the specified lecture section.  
![Add to section](https://user-images.githubusercontent.com/50387112/62734230-7f478e00-b9f6-11e9-9091-356be65ca8be.png)  

 **- Mark as inactive:** Sets the selected student(s) status to inactive.  
 **- Mark as active:** Sets the selected student(s) status to active.  

Don't forget to click the "Apply" button to save your changes.

## Grader Accounts
Setting up a "Grader" account is very simple. First, navigate to the "Users" section of MarkUs and click on the "Graders" tab:  
![Creating New Grader](https://user-images.githubusercontent.com/50387112/59362536-a12bd980-8d01-11e9-80d8-c1b8c6ff5069.png)

This page allows you to view a table of all the current graders set up for this course. Each row of the table includes the grader's username, first and last name(s), an email address and an actions column. To add a new grader click on the "Add a Grader" link on the top right hand corner of the page:  
![Add a Grader](https://user-images.githubusercontent.com/50387112/59363749-aab64100-8d03-11e9-8893-bcf311f3c825.png)

This will take you to the "Add a Grader" page where you will be able to fill in the necessary fields to create a new grader account:  
![Add a Grader John Smith](https://user-images.githubusercontent.com/50387112/59364004-29ab7980-8d04-11e9-9089-c53e3566c4cc.png)

Note that a username, a first name and a last name are required for the account to be created but an email address is NOT required.

Once you have added a grader, their information will show up in the table with the rest of the graders for this course:  
![Grader Table Half](https://user-images.githubusercontent.com/50387112/59366079-b146b780-8d07-11e9-8515-11c97d61a459.png)  

If you wish to edit or delete a grader, then select either the "delete" or "edit" link of the grader's specific row:
![Grader Table Half 2](https://user-images.githubusercontent.com/50387112/59366864-fc14ff00-8d08-11e9-86c5-655c56624623.png)  

The "delete" link will remove the user from the database and the "edit" link will bring you to a page similar to the "Add a Grader" page. Note that once created, it is advised not the change the username of a grader as it could result in login issues. 

> :spiral_notepad: **NOTE:** It is also possible to create many users at once by uploading a CSV file with their information. For more information, check out [[Importing and Exporting Data]].

## Sections
The "Sections" tab allows you to manage the lecture sections for your course. To add a new lecture section, first navigate to the "Sections" tab of MarkUs (Users -> Sections):  
![Sections](https://user-images.githubusercontent.com/50387112/62736197-d64f6200-b9fa-11e9-9dd5-794a3769de30.png)  

Here you will see a list of all the lecture sections currently created for your course. The number in parentheses following each section represents the number of students in that section:  
![Number of Students](https://user-images.githubusercontent.com/50387112/62736381-3a722600-b9fb-11e9-876b-b8e1e570fc01.png)  

To add a new section, click on the "Add a new section" button at the top of the page. This will allow you to enter the name of a new section and then save it. Once this has been done you may add students to that section in the "[Students](#other-actions)" tab.  

Clicking on the name of the lecture section will allow you to see a list of all the students currently in that section.

## Admin Accounts
To see a list of all the admin accounts associated with the course, navigate to the "Admins" tab (Users -> Admins):  
![Admins](https://user-images.githubusercontent.com/50387112/62736707-00555400-b9fc-11e9-9859-6df8e2994756.png)  

Here you will see a table with all the admin information. If you wish to edit admin information, click on the "Edit" hyperlink under the "Actions" column. You are allowed to change your username here but must request a password change from the system admin.  

To add an admin account, click on the "Add an Admin" hyperlink in the top right hand corner of the page. You will be brought to the "Add an Admin" page where you may fill out the required information:  
![Add an Admin](https://user-images.githubusercontent.com/50387112/62736873-7063da00-b9fc-11e9-91d7-a8aa411fca19.png)  

Don't forget to hit the save button when you're finished!