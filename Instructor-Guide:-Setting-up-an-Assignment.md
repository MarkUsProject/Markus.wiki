# Setting Up an Assignment

## Initial Setup
To create a new assignment, once you've logged in, navigate to the "Assignments" tab at the top of the MarkUs website.  
![Assignments Tab Image](https://user-images.githubusercontent.com/50387112/58169612-2e2dc680-7c5f-11e9-821e-b1d9346ec787.png)

Click on the "Create Assignment" button under Manage Course Work.
![Create Assignment Image](https://user-images.githubusercontent.com/50387112/58169839-c75cdd00-7c5f-11e9-9c34-f508fa624135.png)

You will be taken to the initial set-up page for an assignment on MarkUs. From this page you will be able to create and edit a new assignment for your class.

### Properties
This section allows you to set the name and due date for the assignment as well as enable (or disable) a few features you would like your assignment to have:
![Website Properties](https://user-images.githubusercontent.com/50387112/58221464-9f618e00-7ce0-11e9-9af1-4e39b60e3016.png)

**1. Short Identifier** - This is the title that will be used in MarkUs menus and will be the default repository name. Because it is used as a directory name, ensure that is does not contain any spaces. (ex/ A2)  
**2. Repository Folder** - This will be the name of the repository folder your students will pull course files from. You are not allowed to edit this field, it will default to the "Short Identifier".  
**3. Assignment Name** - This is the longer, more descriptive name of the assignment used as its full title. Ensure that is title is not too long but descriptive enough so that the students know what they'll be working on. (ex/ Building a Fish Tank with Java)

![Assignment Name and Short Identifier](https://user-images.githubusercontent.com/50387112/58170522-9aa9c500-7c61-11e9-888e-9b56528e744a.png)

**4. Message** - This section allows you to include any additional information the students may need to know about the assignment. (ex/ Ensure you have read chapters 2 and 3 of the textbook before starting this assignment)  
**5. Due Date** - When you click in this field, a drop-down window will open where you can select the due date from the calendar. You are also able to configure the time (down to the minute) at which you would like the assignment to be due. The due date will be visible to students when they view the assignment. Note that the due date may be changed later on (ex/ to accommodate extensions). Changing the due date after assignments have been received will not affect submitted assignments.

The rest of this section includes check boxes that may be selected or deselected depending on your preferences. Note that in order for students to submit online, the "Allow students to submit through the web interface" box must be checked. If you prefer students to submit through a version control system, then uncheck the "web interface" box and select "version control system".

### Required Files
This section will allow you to specify the names of files that students will be required to submit. Note that in order for this function to be useful, students must be allowed to submit through the web interface (see "Properties"):
![Website Required Files](https://user-images.githubusercontent.com/50387112/58296956-e2d10080-7da3-11e9-96ff-f41a92dc7554.png)
You may add a required file by clicking on the "Add a Required File" link and specifying a name. You may add as many required files as you need and can also delete specific files by clicking the "Delete" link next to the file you'd like to remove.

Students will see a warning message if they have not submitted files with the exact names of the required files. However, they will be permitted to submit files that do not match the required file names.

The following is an image of what the students will see after you've completed the "Properties" and "Required Files" sections (note: in the image there are no required files):

![What Students See -  Properties](https://user-images.githubusercontent.com/50387112/58171960-36890000-7c65-11e9-9905-2f477ab599f8.png)

### Group Properties
This section allows you to enable and configure settings for students to work in a group:
![Website Group Properties](https://user-images.githubusercontent.com/50387112/58296892-9b4a7480-7da3-11e9-98f3-ef8c3bc31cc0.png)

If this is the first assignment (or the first assignment with group work) then the "Students can work in groups" box must be selected to allow groups to be formed on MarkUs. Once checked, it will open up a new box with further settings. These settings include a "Students may form their own group" box which will allow students to create and invite other students to their group. You may specify a minimum and maximum number of students per group. Note that group names are always auto-generated if students are forming their own groups. You can also create groups manually or by uploading a file in the "Groups" tab once an assignment has been created.

If the "Persist groups from previous assignment" box is selected, then a previous assignment must be selected from the drop down list. This list is automatically populated from any previously created assignments for the course. Checking this option will allow you to use the same groups and group repositories from previous assignments. If selected, assignment folders will be created for every group immediately, rather than when a student clicks on the assignment for the first time.

If students are allowed to form their own groups, they will see the following once the assignment has been created:
![Website Group Info 1](https://user-images.githubusercontent.com/50387112/58188476-a8257600-7c86-11e9-900c-14a013aac0ea.png)

Students will then need to have one member of their group click the "Create Group" button which, once done, will create a group and auto-generate a group name. The member will then have to click the "Invite Student(s)" button and input the user names of the other members of their group.
![Website Group Info 2](https://user-images.githubusercontent.com/50387112/58188797-444f7d00-7c87-11e9-8a69-96bd161ebd5d.png)

This is what the students will see when their group is fully formed:
![Website Group Information](https://user-images.githubusercontent.com/50387112/58188127-11f15000-7c86-11e9-9b00-caf89901b01e.png)

If a student is added to a group in error, if they wish to switch groups, or if they want to be removed from a group, you can make this change in the "Groups" section of the assignment.


### Late Submission Policy
This section will allow you to configure the rules surrounding late submissions. MarkUs allows you to choose one of 4 different methods to handle late assignments:  
![WEbsite Late Submission Policy](https://user-images.githubusercontent.com/50387112/58186180-5ed32780-7c82-11e9-8cdf-1747385bd6b1.png)

**1. Accept no late submissions** - This option will warn the students that their submission will not be graded if they submit past the deadline (Note that it does not close the submissions section - simply provides a warning). This is what the students will see if the deadline has passed and they have not submit yet:
![Website Late Warning](https://user-images.githubusercontent.com/50387112/58190279-2899a600-7c8a-11e9-9181-0bdcdef17524.png)
  
**2. Automatically deduct grace credits** - This option allows you to make use of MarkUs's built in grace credit system. Students are given a certain number of grace credits at the start of the course (this can be done in the "Users" tab). They are allowed to use these credits to extend their assignment deadlines by X amount of hours. This X is specified for each assignment in the extra fields that display when this option is selected:
![Website Grace Tokens 1](https://user-images.githubusercontent.com/50387112/58190631-f8063c00-7c8a-11e9-9cbc-6554570fece5.png)
In the example pictured above, if the student submits their assignment up to 2 hours late, they will use up one of their grace tokens. The next grace period is 4 hours, so if the student submits their assignment between 2 and 6 hours late, they will use up two grace tokens (one for the first 2 hours and another one for the extra 4 hours after that). Note that the time bonus is rounded down (ie if a student submits their assignment even one minute late, they will use up a grace token for that X hour time period). The students will be able to see the modified due date if they use up all of their grace tokens:
![Website Grace Tokens 2](https://user-images.githubusercontent.com/50387112/58191293-3bad7580-7c8c-11e9-8488-33322d965633.png)  
Note that for group work, all members of the group must have grace tokens available if they wish to use them for an extension (ie if four members of a group have 6 grace tokens remaining but the fifth member only has 2, the group will only be able to use 2 grace tokens).

**3. Use penalty decay formula** - This option will allow you to use a built-in function that deducts X grade percentage every Y hours for a duration of Z hours. You are able to create multiple time periods in case you want to deduct 5% every hour for the first four hours and then 10% every 6 hours for 12 more hours:
![Website Penalty Decay Formula](https://user-images.githubusercontent.com/50387112/58192498-dd35c680-7c8e-11e9-8452-82ad482609f6.png)
Additional time periods are added by clicking the "Add late period" button and removed by using the delete link. MarkUs will automatically adjust the real time periods for you when adding and deleting.

**4. Set manual penalty periods** - This option allows you to set percentage penalty amounts for specified time periods.
![Website Manual Penalty Periods](https://user-images.githubusercontent.com/50387112/58193522-2e46ba00-7c91-11e9-814f-52531faf18c9.png)
Additional time periods are added by clicking the "Add late period" button and removed by using the delete link. MarkUs will automatically adjust the "From" and "To" times depending on the number of hours you specify in the "After" column.

Note that for each late submission method, in order for the "From" and "To" times to be calculated, a due date must be specified in the "Properties" section.


### Re-mark Requests
This section lets you choose if you wish to allow re-mark requests. If you do, then a re-mark request due date may be specified by choosing a date from the drop down calendar. Specific instructions may also be included in the "Remark Request Instructions" section.
![Website Remark Requests](https://user-images.githubusercontent.com/50387112/58298134-596ffd00-7da8-11e9-83ba-291cbcae3002.png)

Once all the required fields are completed (along with any other fields you choose to fill out), make sure to SAVE your assignment in order for it to be created and available to students!


## Modifying an Assignment After Creation
Once an assignment has been created, you may modify most of the fields from the "Create Assignment" page as well a perform a few more functions. In order to do this, navigate to 


## TODOs

- [x] Talk about Repository Folder

- [ ] Describe the basic setup for an assignment (Assignments -> Settings -> Properties)
  - [ ] Subsection for required files. DONE
  - [ ] Subsection for different use cases for group formation. DONE(ish)
  - [ ] Subsection for different kinds of late penalties ("submission rules"). DONE
- [ ] Setting up a marking scheme (Assignments -> Settings -> Marking Schemes)
- [ ] Tracking submission progress and collecting submissions after the due date (Assignments -> Submissions)
