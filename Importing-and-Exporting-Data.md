# Bulk Upload and Download Data Feature
When needing to upload or download files, users are able to upload and download a grouped set of data contained in a CSV file(or in some cases also a YML file).

## Assignment
Instructors are able to upload and download multiple assignments at once from either a CSV or a YML file. 

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. A short identifier of the assignment.
2. A description of the assignment.
3. The name of the assignment's repository folder.
4. The due date of the assignment.

### YML Keys Associated
The YML keys associated with each field are the following:
* submission_rule
* assignment_stat] = AssignmentStat.new
* token_period
* unlimited tokens

## Annotations
Instructors are able to upload and download annotations for grading an assignment. .CSV and .YML files are supported.
Instructors can edit/delete annotations and add/remove annotation categories.

### Default Parameters
1. A non-empty annotation category name
2. At least one annotation for each annotation category
3. The name of an .yml file of annotations must be "category_text.yml".
4. Annotation categories must be placed in front of all annotations. (For details, please check the template file for uploading annotations)

### How to make a valid file of annotations for uploading to Markus?
* Each annotation category should have its own row
* Each annotation category should have at least one annotation
* Each annotation category name should be placed in the front of its annotations 
* Annotations can be empty strings.
* Unicode and ISO 8859-1 are supported.

### Invalid Files
The following files are not supported:
* Files with an invalid number of rows(less than 4).
* .xls files.
* Non-CSV files with a .csv extension
* Files containing empty annotation category names