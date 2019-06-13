# Marking an Assignment

##### Table of Contents
 - [Setting Up a Grader Account](#setting-up-a-grader-account)
 - [Submissions Table](#submissions-table)
 - [Collecting an Assignment](#collecting-an-assignment)
 - [Marking State](#marking-state)
 - [Grading View](#grading-view)
     - [View Submitted Files](#view-submitted-files)
     - [Annotations](#annotations)
     - [Marks and Summary](#marks-and-summary)
     - [Tags/Notes](#tags/notes)
     - [Set to Complete and Release Marks](#set-to-complete-and-release-marks)

##### Note (IMPORTANT):
Before you will be able to perform any numerical marking (i.e. assigning groups a numerical grade) you must set up a [marking scheme](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-Up-a-Marking-Scheme) for your assignment.

## Setting up a Grader Account
If anyone other than the course instructor (admin) wants to be able to grade a student (or group's) work, they must have a "Grader" account. This means if a course has 4 TAs and everyone wants to be able to grade work, you must set up 4 separate "Grader" accounts - one for each TA. The course instructor does not require a separate account for grading as all marking can also be done from the admin account.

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

## Submissions Table
The first step in marking an assignment is to collect the assignment. To do this, navigate to the "Assignments" tab of MarkUs, click on the assignment you wish to mark and then on the "Submissions" tab:  
![Submissions Tab](https://user-images.githubusercontent.com/50387112/59370317-42ba2780-8d10-11e9-909a-fe48db1864d1.png)

Here you will see a table of all the groups that have been formed (see [How Students Form Groups](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-How-Students-Form-Groups) and [Managing Group Repositories](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Managing-Group-Repositories)):  

| ![Submissions Table Part 1](https://user-images.githubusercontent.com/50387112/59398595-c6026a00-8d5e-11e9-84f6-c4ed33a0485b.png) |
|:-------------:|
| *First three columns shown* |

If students are not allowed to work in groups, then under the "Group" column you will simply see a student's username (as opposed to the group number and a list of usernames). The rest of the table contains information about each group and their submission for that assignment.
 - The **"Repository"** column contains a link to the group's repository (where you can see all the files uploaded to the repo)
 - The **"Submission Date"** column provides the date and time of (TODO ????)
 - The **"Grace Credits Used"** column lists the number of grace credits a group spent on this assignment (field will be blank if no tokens were required)
 - The **"Marking State"** lists the current state of marking of the group's submission (see [Marking State](#marking-state)) 
 - The **"Total Mark"** column lists the group's mark once a grader has started entering marks for the assignment (default is 0).
 - The **"Tags"** column lists any tags created for the submission.  

## Collecting an Assignment
Before you may being grading an assignment, you must first collect the submitted files from each group. To do this, make sure you are on the "Submissions" page of the assignment you wish to grade and select the checkbox(es) of the groups from which you wish to collect. You may also select the box at the top of the column to select all groups. Once satisfied, click on the "Collect Submissions" button to begin collection.  
![Collecting Assignments](https://user-images.githubusercontent.com/50387112/59402773-dc63f200-8d6d-11e9-9d37-0f32c5831a61.png)

**NOTE: MarkUs only allows you to collect submissions AFTER the entire grace credit period has passed.**

When the collect command is executed it checks to see the file version for each submission that meets the due date and/or late penalty set for this assignment. It then creates the views for annotating and grading each submission.

> **WARNING: If the collect operation is carried out after grading has begun (by admin or a TA) this grading work will be overwritten.** To prevent the preceding warning from occurring, ensure that you do not re-collect after any grading work has begun.

Once the files for an assignment have been collected, the marking state of the submission will change from "Not Collected" to "In Progress"

## Marking State
There are four different marking states for a submission:
 1. **Not Collected** - The group has been formed and may have submit work already but nothing has been collected by any TA or admin. All groups should have this status until the deadline to submit (with grace token extension) has passed.
 2. **In Progress** - Either a TA or an admin has collected the submission and is currently working on grading the assignment.
 3. **Complete** - The grading of the assignment has been completed but the mark has not yet been released to the group.
 4. **Released** - The mark has been released to the group along with any annotations that have been made.

## Grading View
Once you have [collected](#collecting-an-assignment) an assignment you may begin grading. This is most likely the part of the process that will take the most time as it is here where you will be able to evaluate the work that the students have done. To get to the grading view, click on the on the name of the group who's work you wish to grade (the group name will turn into a link once the assignment has been collected). After doing this, you'll be taken to the grading view, where you will be able to perform a number of different actions.

### View Submitted Files
swdfasd