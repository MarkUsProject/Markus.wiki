# Remark Requests

## Table of Contents:
- [How it Works](#how-it-works)
- [Uploading Files](#uploading-files)
- [Creating Rules](#creating-rules)
- [Managing Changes after the Assignment has Started](#managing-changes-after-the-assignment-has-started)
- [See Assigned Starter Files](#see-assigned-starter-files)

## How it Works

Starter files are files that will be automatically added to a group's repository when it is created. This allows instructors to easily distribute instructions and template files to students for their assignment.

While setting up an assignment, an instructor can upload files that will be automatically copied to the each group's repository. Ideally this should be done before any groups have been created (see the [Managing Changes](#managing-changes-after-the-assignment-has-started) section if you wish to modify these files after groups have been created).

The instructor can also specify how these uploaded files should be distributed to the groups.

Starter files can be uploaded and configured from the "Starter Files" tab for a given assignment:

![Starter Files Tab](./images/starter-files-tab.png)

## Uploading Files

[Files can be uploaded](./General-Usage#using-the-file-manager) in the "Starter Files Groups" section of this page:

![Starter Files Group](./images/starter-files-groups.png)

New groups can be created by clicking the green + button and removed by clicking the red :X: button. 

Groups can be renamed by clicking the group's name (ex. click "group the first" to change the first group's name in the example above).

You may choose to upload your starter files to a single group or multiple groups as required by the [rules](#creating-rules) you specify.

## Creating Rules

Once starter files have been uploaded you may choose how they will be distributed to each group using the "Starter File Assignment Rules" section: 

![Starter Files Rules](./images/starter-files-rules.png)

- Assign the default starter file group to all students
    - select one starter files group as the default, these files will be given to all newly created groups
- Assign starter file groups by section
    - for each section, select a starter files group to assign. Once a group is created, the section that the members belong to will determine which starter files they receive.
- Randomly select one starter file group
    - when a new group is created, randomly select one of the starter file groups and give all the files in that group.
- Randomly select one top level files or directory from each starter file group
    - when a new group is created, randomly select one top level file (or directory) from each starter file group to give to the new group.
    - if you wish you can choose to rename the files (or directories) when they are copied to the new group's repository. For example, you may not want the students to know which version of the starter files they received so you may choose to rename the directories in "group the other" to simply "files". The students, would then receive a directory containing either the content of "files_version1" or "files_version2" but the name of the directory they would see is just "files". (Select this option to see the renaming interface).

## Managing Changes after the Assignment has Started

If a group has already been created for this assignment and you modify the starter files on this page you will see a warning at the top of the page:

![Starter Files Warning](./images/starter-files-warning.png)

Any changes that you make will not affect files that have already been copied to groups' respositories. However, students may choose to download the new version of their starter code (with any additional changes applied) when they view [the assignment on MarkUs](./Student-Guide
). 

If you make changes to the starter files it is highly recommended tht you tell your students that they must log in to MarkUs to download the new version of the starter code.

## See Assigned Starter Files

After students have started to create groups for the assignment, you can see which groups were assigned which starter files by clicking the "Download assigned starter files csv" link. This will download a csv file mapping the group to the starter file (or directory) assigned to that group. 

This is useful when using either of the "random" rules to see how the files were distributed.
