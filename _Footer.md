# Bulk Upload and Download Data Feature
When needing to upload or download files, users are able to upload and download a grouped set of data contained in a CSV file(or in some cases also a YML file).

## Assignment
Instructors are able to upload and download multiple assignments at once from either a CSV or a YML file. 

### Default Fields
The file should have four default fields:
1. A short identifier of the assignment.
2. A description of the assignment.
3. The name of the assignment's repository folder.
4. The due date of the assignment.

### Invalid Files
The following files are not supported:
* Files with an invalid number of rows(less than 4).
* .xls files.
* Non-csv files with a .csv extension

## Annotations
Instructors are able to upload and download annotations for grading an assignment. .CSV and .YML files are supported.

### Default Parameters
* To upload/download all annotations in .CSV file:
1. Each annotation category should have its own row.
2. Each annotation category's name should be defined in the first column of each row.
3. 