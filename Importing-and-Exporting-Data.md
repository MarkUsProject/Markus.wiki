# Bulk Upload and Download Data Feature
When needing to upload or download files, users are able to upload and download a grouped set of data contained in a CSV file(or in some cases also a YAML file).

## Assignment
Instructors are able to upload and download multiple assignments.

### Upload and Download Format
* CSV and YAML files are supported for both uploads and downloads.

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. A short identifier of the assignment.
2. A description of the assignment.
3. The name of the assignment's repository folder.
4. The due date of the assignment.

### YAML Keys Associated
The required YAML keys associated with each field are the following:
* :short_identifier
* :description
* :repository_folder
* :due_date

## Annotations
Instructors are able to upload and download annotations for grading an assignment.
Instructors can edit/delete annotations and add/remove annotation categories.

### Upload and Download File Format
* CSV and YAML files are supported for both uploads and downloads.

### Default Parameters
1. A non-empty annotation category name
2. At least one annotation for each annotation category
3. Annotation categories must be placed in front of all annotations. (For details, please check the template file for uploading annotations)

### How to make a valid file of annotations for uploading to MarkUs?
* Each annotation category should have its own row
* Each annotation category should have at least one annotation
* Each annotation category name should be placed in the front of its annotations 
* Annotations can be empty strings.
* Unicode and ISO 8859-1 are supported.

_Notice: The following files are invalid:_
1. CSV files / YAML files contain empty annotation category names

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
* CSV and YAML files are supported for both uploads and downloads.

### Required Fields For a CSV File
The file should have four required fields that must be specified in this order:
1. Tag name
2. Tag Description
3. Name of the user of the tag

## Invalid Files
The following files are not supported:
* .XLS files.
* Non-CSV files with .csv extension
* Non-YML files with .yml extension
* Fileless submissions