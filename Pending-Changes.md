# PR 5551

Add link `R` to list at https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Assignments--Automated-Testing#tester-types which links to:

#### R

- *Package requirements*: In this section you may specify additional CRAN (https://cran.r-project.org/) packages required by your tests. Use a space to separate different package names.


# Proposed Change to the "Instructor-Guide--Importing-and-Exporting-Data" page

**Overview:** In order to provide proper documentation on the the zip file that is downloaded/uploaded when copying an assignment to a new instance, a new section must be added to the "Instructor-Guide--Importing-and-Exporting-Data" page. 

This change relates to pull request [#5498](https://github.com/MarkUsProject/Markus/pull/5498) as it adds a new modal that links to a page 
to give the user more documentation when uploading the related zip file. 

This new section will be called "Assignment Configuration" and will be added at the end of the page as an additional section. 

It will look like the following (note that the supported formats is subject to change as the feature gets implemented):

## Assignment Configuration

Instructors are able to upload/download a group of files that contain all the settings and files required to configure an assignment (that is, it's properties, tags, criteria, annotations, starter files and automated tests). 

### Supported formats

A zip file that contains the following yml files for an assignment:

- [properties](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Importing-and-Exporting-Data#assignments) 
- [tags](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Importing-and-Exporting-Data#tags) 
- [criteria](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Importing-and-Exporting-Data#criteria)
- [annotation categories](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Importing-and-Exporting-Data#annotation-categories) (excluding one time annotations)
- starter file settings
- automated test settings

In addition, the zip file contains two folders that contain:

- An assignment's starter files
- An assignment's automated test files

> **Note:**  
> The contents of the yml files and folders may be modified for offline configuration but when uploading,
the names of the yml files and folders within the zip file MUST NOT be changed.





