# Bulk Upload and Download Data Feature
When needing to upload or download files, users are able to upload and download a grouped set of data contained in a CSV file(or in some cases also a YML file).

## Assignment
Instructors are able to upload and download multiple assignments.

### Upload and Download Format
* CSV and YML files are supported for both uploads and downloads.

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. A short identifier of the assignment.
2. A description of the assignment.
3. The name of the assignment's repository folder.
4. The due date of the assignment.

### YML Keys Associated
The required YML keys associated with each field are the following:
* :short_identifier
* :description
* :repository_folder
* :due_date

## Annotations
Instructors are able to upload and download annotations for grading an assignment.
Instructors can edit/delete annotations and add/remove annotation categories.

### Upload and Download File Format
* CSV and YML files are supported for both uploads and downloads.

### Default Parameters
1. Non-empty annotation category name(s)
2. Annotation(s) for each annotation category

### How to make a valid file of annotations for uploading to MarkUs?
* Annotations can be blank.
* Annotation category names cannot be blank.
* For CSV files, each annotation category should have its own row. Each annotation category name should be placed in the front of its annotations. One line for each annotation category name and its annotation texts. An annotation category name and its annotation texts are separated by `,`.
* For YML files, all annotation categories should be under one block. For an annotation category, each annotation text under it should begin with `-` and occupy one line.


(For details, please check the template file for uploading annotations)

## TAs
Instructors are able to upload/download a list of TAs.

### Upload and Download Format
* Only CSV files are supported for uploads.
* CSV and XML files are supported for downloads

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. Username of TA
2. Last name of TA
3. First name of TA

## Tags
Instructors are able to upload/download a list of tags.

### Upload and Download Format
* CSV and YML files are supported for both uploads and downloads.

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. Tag name
2. Tag Description
3. Name of the user of the tag


## Marking criteria
Instructors can upload all marking criteria as a YML file.

### Default Parameters for a criteria
1. Name
2. Type(Key: "type")
3. Maximum of marks(Key: "max_mark")

### Template for a rubric criteria
criterion_name:\\
  \tab \tabmax_mark: max_mark
  \tab \tablevel_0:\\
    \tab \tab name: level_name
    \tab \tab description: level_description
  \tabta_visible: true
  \tab peer_visible: false
_There are only 5 levels for a rubric criterion. (level_0, level_1, level_2, level_3, level_4)_

### Rules in Common
_All keys are case-sensitive and the order of keys does not matter._
_TA/Peer visibility is optional. By default, ta_visible: true and peer_visibility: false._
_max_mark only allows numbers with at most one digit after decimal point._



## Invalid Files
The following files are not supported:
* .XLS files.
* Non-CSV files with .csv extension
* Non-YML files with .yml extension
* Fileless submissions