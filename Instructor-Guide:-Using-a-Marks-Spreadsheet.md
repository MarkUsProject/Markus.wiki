# Using a Marks Spreadsheet

## Table of Contents:
 - [Grades Tab](#grades-tab)
     - [Columns](#columns)
     - [Releasing Marks](#Releasing-marks)
     - [Unreleasing Marks](#unreleasing-marks)
 - [Graders Tab](#graders-tab)
     - [Table Info](#table-info)
     - [Assigning](#assigning)

> :spiral_notepad: **NOTE:** Make sure you have read the [set-up page](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-up-a-Marks-Spreadsheet#setup) for marks spreadsheets before proceeding with this section.

## Grades Tab
In the grades tab you will be able to interact with your created spreadsheet. To navigate to to the "Grades" tab of your spreadsheet click on Assignments -> *your spreadsheet* -> Grades:  
![Grades Tab](https://user-images.githubusercontent.com/50387112/62316610-e2b94500-b465-11e9-9437-e1c8f9dca600.png)  

The grades tab will automatically load all the active students in your course into the spreadsheet. If you wish to display inactive students as well, click on the "Display inactive students" checkbox at the top of the page:  
![Display inactive students](https://user-images.githubusercontent.com/50387112/62316767-37f55680-b466-11e9-919c-52ed1cc78d7a.png)  

### Columns
The marks spreadsheet contains a number of columns:  

* **User Name:** Contains the username of the student (the name they use to log into MarkUs)  
* **Section:** Contains the lecture section of the student. If no lecture section has been specified, then the field will be blank. Students may be placed into lecture sections from the "Users" page (See the "[Managing Course Personnel](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Managing-Course-Personnel)" page for more information).
* **First Name:** The first name of the student.
* **Last Name:** The last name of the student.
* **Column(s):** This is the main feature of the spreadsheet. You will now see the columns that you have created in the [properties](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-up-a-Marks-Spreadsheet#properties) tab:  
![Columns In Spreadsheet](https://user-images.githubusercontent.com/50387112/62317533-e8b02580-b467-11e9-9344-b5c68751a6ae.png)  
    * Each column will list its name (i.e. "Question 1") and the mark associated with the column (i.e. 12.0).
    * At the very end of your specified columns will be the "Total" column **if you checked the "Show total" checkbox in the [set-up](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-up-a-Marks-Spreadsheet#setup) section**. The total column will have the sum of the **non-bonus mark columns** in parentheses.  
    * The columns will all start empty and you may add in values for each student depending on their mark for each column. Negative values are not allowed however you may include values greater than what was specified for the column.
    * You may not modify the "Total" column.  
    * The values in the table will save on their own and you do not have to press any special save button.
* **State:** Contains the release state of the spreadsheet. Possible values are "blank" if the student's marks have not been released yet or "Released" if they have.

### Releasing Marks
Once you create a spreadsheet, students will be able to see that there is a spreadsheet for their course but they will not be able to see their individual marks until you release them. To do this, click the checkbox of the rows of the students who's marks you'd like to release. You may select all the rows at once by clicking the top left checkbox:  
![Selecting Rows](https://user-images.githubusercontent.com/50387112/62319526-2adb6600-b46c-11e9-989f-626dd30ef67e.png)  

Then, click on the "Release Marks" button:  
![Release Marks](https://user-images.githubusercontent.com/50387112/62320482-45aeda00-b46e-11e9-975d-dc448b497751.png)  

The "State" column should say "Released" for all the marks that have been successfully released (you may need to refresh the page a few times). Once this procedure is complete the students will be able to see their marks for each column and their total (if specified).

### Unreleasing Marks
Once a spreadsheet row has been released to a student, the student's column marks may not be changed. However, if you wish to modify their marks, you may unrelease their spreadsheet. To do this, simply select the row of the student who's marks you'd like to unrelease and click on the "Unrelease Marks" button:  
![Unrelease Marks](https://user-images.githubusercontent.com/50387112/62324412-75161480-b477-11e9-8e58-aa89bab942dc.png)  

Once this is done you may modify the student's column marks once again.

## Graders Tab
The graders tab can be used to assign graders to specific students. Once you assign a grader to a student, they will be able to perform all the same actions as the instructor account (including releasing marks). However, they may only perform these actions on students that have been assigned to them.  

To assign a grader, navigate to the "Graders" tab by clicking on Assignments -> *your spreadsheet* -> Graders:  
![Graders Marks Spreadsheets](https://user-images.githubusercontent.com/50387112/62321243-316bdc80-b470-11e9-9199-936b96020784.png)  

### Table Info
When you arrive at the "Manage Graders" page you will see a table of graders:  
![Graders Table](https://user-images.githubusercontent.com/50387112/62321356-709a2d80-b470-11e9-8190-3b7b031d560e.png)  

* **User Name:** The username of the grader.  
* **Name:** The full name of the grader.
* **Students:** The number of students currently assigned to that grader for this spreadsheet.

You will also see a table of students:  
![Students Table](https://user-images.githubusercontent.com/50387112/62321401-8b6ca200-b470-11e9-94d7-021b68a9fb83.png)  

* **Section:** The lecture section the student is in.
* **User Name:** The username of the student.  
* **Name:** The full name of the student.
* **Graders:** The user names of the graders currently assigned to that student.

### Assigning
There are three actions you may perform in terms of assigning/ unassigning:  
 
**1.  Assign grader(s):** To perform this action you must select a grader from the grader table and at least one student from the student table by clicking on their check boxes. Then, click the "Assign grader(s)" button:  
![Assign Graders](https://user-images.githubusercontent.com/50387112/62322284-b821b900-b472-11e9-8a13-a2b55c1dcaa1.png)  

Once this is done, the name of the grader will appear in the "Graders" column of the students who they will be able to mark:  
![Assigned Grader](https://user-images.githubusercontent.com/50387112/62322427-12227e80-b473-11e9-89a9-5913f8f98cb8.png)  

**2. Randomly assign grader(s):** This does the same thing as "Assign grader(s)" but it randomly assigns the graders (as opposed to you choosing who goes where). If multiple graders are selected the randomizer will assign the graders students as evenly as possible (e.g. 3 graders, 10 students, each graders will receive 3, 3, and 4 students respectively).

**3. Unassign grader(s):**  This action will unassign graders that have already been assigned to students. To unassign a grader, you must select the student to which they are assigned, select the grader's row in the graders column and then click on the "Unassign grader(s)" button:  
![Unassign Graders](https://user-images.githubusercontent.com/50387112/62323971-7b57c100-b476-11e9-80e8-a7a428858909.png)  


## TODO
 - [x] Insert Link to "users" page under "columns"