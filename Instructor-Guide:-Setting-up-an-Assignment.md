# Setting Up an Assignment

##### Table of Contents:
 - [Initial Setup](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#initial-setup)
    - [Properties](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#properties)
    - [Required Files](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#required-files)
    - [Group Properties](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#group-properties)
    - [Late Submission Policy](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#late-submission-policy)
    - [Re-mark Requests](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#re-mark-requests)
    - [Saving Changes](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#saving-changes)
 - [What Students Will See...](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#what-students-will-see-eventually-move-this-section-off-this-page)
 - [Modifying An Assignment After Creation](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#modifying-an-assignment-after-creation)
     - [Uploading Starter Code](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide%3A-Setting-up-an-Assignment#uploading-starter-code)


## Initial Setup
To create a new assignment navigate to the "Assignments" tab at the top of the MarkUs website.  
![Website Create Assignment](https://user-images.githubusercontent.com/50387112/58661788-bdd61380-82f6-11e9-8d55-9d858d87e05c.png)

Click on the "Create Assignment" button under Manage Course Work.
![Create Assignment](https://user-images.githubusercontent.com/50387112/58661918-07bef980-82f7-11e9-9a7f-29b7adc9d85b.png)

You will be taken to the initial set-up page for an assignment on MarkUs. From this page you will be able to create and edit a new assignment for your class.

### Properties
This section allows you to set the name and due date for the assignment as well as enable (or disable) a few features you would like your assignment to have:

![Website Properties](https://user-images.githubusercontent.com/50387112/58423483-3d4bb480-8063-11e9-8236-2e28498f98fc.png)

**1. Short Identifier**: This is the title that will be used in MarkUs menus and will be the default repository name. Because it is used as a directory name, ensure that it does not contain any spaces.  
**2. Repository Folder**: This will be the name of the repository folder your students will pull course files from. You are not allowed to edit this field, it will default to the "Short Identifier".  
**3. Assignment description**: This is the longer, more descriptive name of the assignment used as its full title.  
**4. Message**: This section allows you to include any additional information the students may need to know about the assignment. (ex/ Ensure you have read chapters 2 and 3 of the textbook before starting this assignment)  
**5. Due Date**: This section lets you set the due date for the assignment. You are able to configure the time (down to the minute) at which you would like the assignment to be due. The due date will be visible to students when they view the assignment. Note that the due date may be changed later on (ex/ to accommodate class-wide extensions). Changing the due date after submissions have been collected will not affect submitted assignments.

The rest of this section includes check boxes that may be selected or deselected depending on your preferences. Note that in order for students to submit online, the "Allow students to submit through the web interface" box must be checked. If you prefer students to submit through a version control system, then uncheck the "web interface" box and select "version control system".

### Required Files
This section will allow you to specify the names of files that students will be required to submit:  
![Website Required Files](https://user-images.githubusercontent.com/50387112/58426262-fb723c80-8069-11e9-8ebd-be47c4649792.png)  
You may add a required file by clicking on the "Add a Required File" link and specifying a name. You may add as many required files as you need and may also delete specific files by clicking the "Delete" link next to the file you'd like to remove. If you want your required file to be of a specific type (ex/ a text file, an image, etc.), then that may be specified by adding the file's type extension at the end of the name.

If you want students to only be able to submit files with the correct file names and extension types, then select the "Only allow students to submit the required files" checkbox. When this is checked, students will see a warning message and will be unable to submit files that do not match the required names and types.


### Group Properties
This section allows you to enable and configure settings for students to work in a group:
![Website Group Properties](https://user-images.githubusercontent.com/50387112/58296892-9b4a7480-7da3-11e9-98f3-ef8c3bc31cc0.png)

If this is the first assignment (or the first assignment with group work) then the "Students can work in groups" box must be selected to allow groups to be formed on MarkUs. Once checked, it will open up a new box with further settings. These settings include a "Students may form their own group" box which will allow students to create and invite other students to their group. You may specify a minimum and maximum number of students per group. Note that group names are always auto-generated if students are forming their own groups. You can also create groups manually or by uploading a file in the "Groups" tab once an assignment has been created.

If the "Persist groups from previous assignment" box is selected, then a previous assignment must be selected from the drop down list. This list is automatically populated from any previously created assignments for the course. Checking this option will allow you to use the same groups and group repositories from previous assignments. See the "[Managing Group Repositories](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Managing-Group-Repositories)" page for more information.

If you would like to see what students need to do to form their own groups once you have configured all the settings, please see the "[How Students Form Groups](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-How-Students-Form-Groups)" page.


### Late Submission Policy
This section will allow you to configure the rules surrounding late submissions. MarkUs allows you to choose one of 4 different methods to handle late assignments:  
![WEbsite Late Submission Policy](https://user-images.githubusercontent.com/50387112/58186180-5ed32780-7c82-11e9-8cdf-1747385bd6b1.png)

**1. Accept no late submissions**: This option will warn the students that their submission will not be graded if they submit past the deadline. Note that it does not close the submissions section it simply provides a warning (this is true for all submission rules). 
  
**2. Automatically deduct grace credits** - This option allows you to make use of MarkUs's built in grace credit system. Students are given a certain number of grace credits at the start of the course (this can be done in the "Users" tab). They are allowed to use these credits to extend their assignment deadlines by X amount of hours. This X is specified for each assignment in the extra fields that display when this option is selected:
![Website Late Submission Policy](https://user-images.githubusercontent.com/50387112/58427871-dcc27480-806e-11e9-804a-250462539197.png)
In the example pictured above, if the student submits their assignment up to 2 hours late, they will use up one of their grace tokens. The next grace period is 4 hours, so if the student submits their assignment between 2 and 6 hours late, they will use up two grace tokens (one for the first 2 hours and another one for the extra 4 hours after that). Note that the time bonus is rounded down (i.e. if a student submits their assignment even one minute late, they will use up a grace token for that X hour time period). For group work, all members of the group must have grace tokens available if they wish to use them for an extension (ex/ if four members of a group have 6 grace tokens remaining but the fifth member only has 2, the group will only be able to use 2 grace tokens).

**3. Use penalty decay formula** - This option will allow you to use a built-in function that deducts X grade percentage every Y hours for a duration of Z hours. You are able to create multiple time periods in case you want to deduct 5% every hour for the first four hours and then 10% every 6 hours for 12 more hours:
![Website Penalty Decay Formula](https://user-images.githubusercontent.com/50387112/58428331-2069ae00-8070-11e9-9062-d0d966c04e14.png)
Additional time periods are added by clicking the "Add late period" button and removed by using the delete link. MarkUs will automatically adjust the real time periods for you when adding and deleting.

**4. Set manual penalty periods** - This option allows you to set percentage penalty amounts for specified time periods.
![Website Manual Penalty Periods](https://user-images.githubusercontent.com/50387112/58193522-2e46ba00-7c91-11e9-814f-52531faf18c9.png)
Additional time periods are added by clicking the "Add late period" button and removed by using the delete link. MarkUs will automatically adjust the "From" and "To" times depending on the number of hours you specify in the "After" column.

Note that for each late submission method, in order for the "From" and "To" times to be calculated, a due date must be specified in the "Properties" section. If a date is not specified then the "From" and "To" sections will be empty or read "Invalid Date":
![Website Invalid Date](https://user-images.githubusercontent.com/50387112/58428837-c8cc4200-8071-11e9-88a5-a3d0f15bc2c9.png)


### Re-mark Requests
This section lets you choose if you wish to allow re-mark requests. If you do, then a re-mark request due date may be specified by choosing a date from the drop down calendar. Specific instructions for the students may also be included in the "Remark Request Instructions" section.  
![Website Remark Requests](https://user-images.githubusercontent.com/50387112/58298134-596ffd00-7da8-11e9-83ba-291cbcae3002.png)


### Saving Changes
Once all the required fields are completed (along with any other fields you choose to fill out), make sure to SAVE your assignment in order for it to be created and available to students!

If an assignment is created in error or you wish to delete an assignment, this can be done by navigating to the "Properties" tab of the assignment you wish to delete and checking the "Hide assignment from students" box:
![WEbsite Deleting Assignment](https://user-images.githubusercontent.com/50387112/58656738-d2141380-82ea-11e9-8388-ff3ead750ee7.png)  
Although this does not delete the assignment from your dashboard, it does remove it from all of the student accounts. Students will neither be able to see nor access deleted assignments.


## What students will see... (Eventually move this section off this page)
This is a brief section who's purpose is to give you an idea of what the students will see depending on the properties you configure for your assignments.

First of all, the following image illustrates the difference between the "Assignment Description" and the "Short Identifier". This is a screenshot of the what the students will see if the short identifier is set to something like "A1" and the description is "Conditionals and Loops":  
![Assignment Description and Short Identifier](https://user-images.githubusercontent.com/50387112/58658206-f9b8ab00-82ed-11e9-9ff5-877078eea5cf.png)

The following is an image of what the students will see when they click on the assignment after you've completed the "Properties" and "Required Files" sections (note: in the image there are no required files):
![What Students See -  Properties](https://user-images.githubusercontent.com/50387112/58171960-36890000-7c65-11e9-9905-2f477ab599f8.png)

This is what the students will see if the deadline has passed and they have not submit yet: (Take this out probably)
![Website Late Warning](https://user-images.githubusercontent.com/50387112/58190279-2899a600-7c8a-11e9-9181-0bdcdef17524.png)

The students will be able to see the modified due date if they use up all of their grace tokens:
![Website Grace Tokens 2](https://user-images.githubusercontent.com/50387112/58658863-82841680-82ef-11e9-8cc2-057eb8217f97.png)

Finally, this is what the students will see when they click on the assignment after all the information from the "Initial Setup" section has been filled out:
![Website Full View](https://user-images.githubusercontent.com/50387112/58658535-adba3600-82ee-11e9-86cd-dca562cbed75.png)


## Modifying an Assignment After Creation
Once an assignment has been created, you are still allowed to modify most of the fields from the "Create Assignment" page that you just filled out. This can be done by navigating to the "Assignments" (1) tab, clicking on the assignment you wish to modify, and then clicking on the "Settings" (2) and then "Properties" (3) tabs:   
![Website Edit Assignment](https://user-images.githubusercontent.com/50387112/58756344-d2680680-84c4-11e9-9a4f-af50a0c5cc00.png)

All the fields on this page are the same as the ones from the "Create Assignment" section with the exception of "Upload Starter Code".

### Uploading Starter Code
This section will allow you to upload starter code (or any file) so that it may be available to students working on this assignment. To do this, first click on the "Add New File" link on the right hand side of the page. This will bring up the following screen:  
![Add New Files](https://user-images.githubusercontent.com/50387112/58659992-4f8f5200-82f2-11e9-9a0e-606243ac98bb.png)

From here click on the "Choose Files" button and navigate to the location of the file you wish to upload (note that you must upload files one at a time). Once finished, click the "Upload" button to upload the file to the MarkUs repo. Once complete it should look something like this:   
![Uploaded Files](https://user-images.githubusercontent.com/50387112/58660462-7d28cb00-82f3-11e9-9c32-593f3c6b92a5.png)

Now, when students form a new group, they will have access to the files you've uploaded.

Note that if groups are created before any starter code is uploaded, you must check the "Overwrite group files" box and click Update so they may have access to the starter code:  
![Overwrite group files](https://user-images.githubusercontent.com/50387112/58660810-5028e800-82f4-11e9-96a9-ef4b7f23a50b.png)

In order to delete a file from the repo, simply select the file you wish to delete and a "Delete" link will appear beside the "Add New File" link:   
![Delete Files From Repo](https://user-images.githubusercontent.com/50387112/58660995-b877c980-82f4-11e9-8598-21223c46dab7.png)

Once you click on the "Delete" link a confirmation box will pop up beside the file you are trying to delete:  
![Confirm Deletion](https://user-images.githubusercontent.com/50387112/58661130-15737f80-82f5-11e9-884e-3c3dd5c1881d.png)

Simply click this button and you're all done!

The last feature of the "Upload Starter Code" section is the "Filter files" search bar. This is simply a search tool that MarkUs provides to allow you to quickly find any files you may have already uploaded.

#TODO On This Page
 - [ ] Fix images
     - [ ] The 1,2,3 stuff
     - [ ] Make sure all screenshots are large enough
     - [ ] Make sure they're all similar
     - [ ] Use boxes
 - [ ] Move the "Stuff Students Will See" to another page
