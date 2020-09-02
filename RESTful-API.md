# RESTful API Documentation

This document provides an overview of the MarkUs RESTful API for use by developers as well as instructors. The API allows the use of standard HTTP methods such as GET, PUT, POST and DELETE to manipulate and retrieve resources. Those resources may also be retrieved either individually or from within collections.

## General

### Authentication

Authentication with the RESTful API is done using the HTTP Authorization header. The authorization method used is "MarkUsAuth", and should precede the encoded API token that can be found on the MarkUs Dashboard.

To retrieve your API token: 1. Log in to MarkUs as an Admin or TA 2. Scroll to the bottom of the page, where you'll find your API key/token

Given `MzNjMDcwMDhjZjMzY2E0NjdhODM2YWRkZmFhZWVjOGE=` as one's MarkUs API token, an example header would include: `Authorization: MarkUsAuth MzNjMDcwMDhjZjMzY2E0NjdhODM2YWRkZmFhZWVjOGE=`

To test your auth key, feel free to try the following from a terminal:

    curl -H "Authorization: MarkUsAuth YourAuthKey" "http://example.com/api/users"

Replacing YourAuthKey and the example.com as necessary, the above command would return a list of all users in that particular MarkUs installation. Otherwise, if the authentication isn't successful, you'll receive an error with a 403 Forbidden HTTP Status Code. (should be 401 Unauthorized)

**Resetting Authentication Keys**

In case of stolen authentication tokens, they can be globally reset by the system administrator using the *markus:reset\_api\_key* rake task. For example:

    $ cd path/to/markus/app
    $ bundle exec rake markus:reset_api_key

### Response Formats

As with other RESTful APIs, both XML and JSON responses are supported. XML version 1.0 with UTF-8 encoding is the default response format used by the API. As would be expected, the response consists of an XML declaration followed by a root element, attributes, and may contain child elements and nested attributes. Due to it being the default format, the API will respond with XML if a .xml extension is present in the URL, or if no extension is provided. The following is an example XML response:

    <?xml version="1.0" encoding="UTF-8"?>
    <user>
      <notes-count>1</notes-count>
      <grace-credits>0</grace-credits>
      <last-name>admin</last-name>
      <type>Admin</type>
      <first-name>admin</first-name>
      <id>1</id>
      <user-name>a</user-name>
    </user>

If a .json extension is used in the URL, a JSON response will be rendered. Its simpler format consists of objects, represented as associative arrays. To request a JSON response using CURL, one can use the following:

    curl -H "Authorization: MarkUsAuth YourAuthKey" "http://example.com/api/users/1.json"

Which would result in the following output (which has been formatted for readability):

    {
      "id":1,
      "last_name":"admin",
      "first_name":"admin",
      "notes_count":1,
      "type":"Admin",
      "user_name":"a",
      "grace_credits":0
    }

### RESTful Resources

Methods on resources and collections available via the MarkUs API conform to Rails' RESTful routes. They consist of the following:

    GET    - collection - List resources along with attributes in a collection
    POST   - collection - Create a new entry in the collection
    GET    - resource   - Retrieve a single resource
    PUT    - resource   - Replace a resource, or update parts of a resource
    DELETE - resource   - Delete a resource

And the above correspond to the following default Rails routes: index, new, show, update, and destroy. Furthermore, nested routes allow us to take advantage of the relationship between different collections, sub-collections, and resources.

For example, a GET request on `/api/users`, with users being a collection, would return all users by default assuming no filters or other arguments. `/api/users/1`, which corresponds to a resource in the collection of users, would return only that user which identified by the unique id 1. To further illustrate, `/api/users/1/notes`, with notes being a sub-collection, would return a list of all notes related to the user identified by the id 1. Sub-collections return only those resources which belong or apply to the parent resource.

### Available Routes

[`POST     /api/users/create_or_unhide`](#post-apiuserscreate_or_unhide)  
[`PUT      /api/users/update_by_username`](#put-apiusersupdate_by_username)  
[`GET      /api/users`](#get-apiusers)  
[`POST     /api/users`](#post-apiusers)  
[`GET      /api/users/:id`](#get-apiusersid)  
[`PUT      /api/users/:id`](#put-apiusersid)  
[`DELETE   /api/users/:id`](#delete-apiusersid)  
  
[`PUT      /api/grade_entry_forms/:id/update_grades`](#put-apigrade_entry_formsidupdate_grades)  
[`GET      /api/grade_entry_forms`](#get-apigrade_entry_forms)  
[`POST     /api/grade_entry_forms`](#post-apigrade_entry_forms)  
[`GET      /api/grade_entry_forms/:id`](#get-apigrade_entry_formsid)  
[`PUT      /api/grade_entry_forms/:id`](#put-apigrade_entry_formsid)  
  
[`DELETE   /api/assignments/:assignment_id/groups/:group_id/submission_files/remove_file`](#delete-apiassignmentsassignment_idgroupsgroup_idsubmission_filesremove_file)  
[`DELETE   /api/assignments/:assignment_id/groups/:group_id/submission_files/remove_folder`](#delete-apiassignmentsassignment_idgroupsgroup_idsubmission_filesremove_folder)  
[`POST     /api/assignments/:assignment_id/groups/:group_id/submission_files/create_folders`](#post-apiassignmentsassignment_idgroupsgroup_idsubmission_filescreate_folders)  
[`GET      /api/assignments/:assignment_id/groups/:group_id/submission_files`](#get-apiassignmentsassignment_idgroupsgroup_idsubmission_files)  
[`POST     /api/assignments/:assignment_id/groups/:group_id/submission_files`](#post-apiassignmentsassignment_idgroupsgroup_idsubmission_files)   
  
[`GET      /api/assignments/:assignment_id/groups/:group_id/feedback_files`](#get-apiassignmentsassignment_idgroupsgroup_idfeedback_files)  
[`POST     /api/assignments/:assignment_id/groups/:group_id/feedback_files`](#post-apiassignmentsassignment_idgroupsgroup_idfeedback_files)  
[`GET      /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id`](#get-apiassignmentsassignment_idgroupsgroup_idfeedback_filesid)  
[`PUT      /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id`](#put-apiassignmentsassignment_idgroupsgroup_idfeedback_filesid)  
[`DELETE   /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id`](#delete-apiassignmentsassignment_idgroupsgroup_idfeedback_filesid)  
  
[`GET      /api/assignments/:assignment_id/groups/:group_id/test_group_results`](#get-apiassignmentsassignment_idgroupsgroup_idtest_group_results)  
[`POST     /api/assignments/:assignment_id/groups/:group_id/test_group_results`](#post-apiassignmentsassignment_idgroupsgroup_idtest_group_results)  
[`GET      /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id`](#get-apiassignmentsassignment_idgroupsgroup_idtest_group_resultsid)  
[`PUT      /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id`](#put-apiassignmentsassignment_idgroupsgroup_idtest_group_resultsid)  
[`DELETE   /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id`](#delete-apiassignmentsassignment_idgroupsgroup_idtest_group_resultsid)  
  
[`GET      /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results`](#get-apiassignmentsassignment_idgroupsgroup_idtest_group_resultstest_group_result_idtest_results)  
[`POST     /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results`](#post-apiassignmentsassignment_idgroupsgroup_idtest_group_resultstest_group_result_idtest_results)  
[`GET      /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id`](#get-apiassignmentsassignment_idgroupsgroup_idtest_group_resultstest_group_result_idtest_resultsid)  
[`PUT      /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id`](#put-apiassignmentsassignment_idgroupsgroup_idtest_group_resultstest_group_result_idtest_resultsid)  
[`DELETE   /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id`](#delete-apiassignmentsassignment_idgroupsgroup_idtest_group_resultstest_group_result_idtest_resultsid)  
  
[`GET      /api/assignments/:assignment_id/groups/annotations`](#get-apiassignmentsassignment_idgroupsannotations)  
[`GET      /api/assignments/:assignment_id/groups/group_ids_by_name`](#get-apiassignmentsassignment_idgroupsgroup_ids_by_name)  
[`GET      /api/assignments/:assignment_id/groups/:id/annotations`](#get-apiassignmentsassignment_idgroupsidannotations)  
[`POST     /api/assignments/:assignment_id/groups/:id/add_annotations`](#post-apiassignmentsassignment_idgroupsidadd_annotations)  
[`POST     /api/assignments/:assignment_id/groups/:id/add_members`](#post-apiassignmentsassignment_idgroupsidadd_members)  
[`POST     /api/assignments/:assignment_id/groups/:id/create_extra_marks`](#post-apiassignmentsassignment_idgroupsidcreate_extra_marks)  
[`PUT      /api/assignments/:assignment_id/groups/:id/update_marks`](#put-apiassignmentsassignment_idgroupsidupdate_marks)  
[`PUT      /api/assignments/:assignment_id/groups/:id/update_marking_state`](#put-apiassignmentsassignment_idgroupsidupdate_marking_state)  
[`DELETE   /api/assignments/:assignment_id/groups/:id/remove_extra_marks`](#delete-apiassignmentsassignment_idgroupsidremove_extra_marks)  
[`GET      /api/assignments/:assignment_id/groups`](#get-apiassignmentsassignment_idgroups)  
[`POST     /api/assignments/:assignment_id/groups`](#post-apiassignmentsassignment_idgroups)  
[`GET      /api/assignments/:assignment_id/groups/:id`](#get-apiassignmentsassignment_idgroupsid)  
[`PUT      /api/assignments/:assignment_id/groups/:id`](#put-apiassignmentsassignment_idgroupsid)  
[`DELETE   /api/assignments/:assignment_id/groups/:id`](#delete-apiassignmentsassignment_idgroupsid)  
  
[`GET      /api/assignments/:assignment_id/starter_file_groups/:id/entries`](#get-apiassignmentsassignment_idstarter_file_groupsidentries)  
[`POST     /api/assignments/:assignment_id/starter_file_groups/:id/create_file`](#post-apiassignmentsassignment_idstarter_file_groupsidcreate_file)  
[`POST     /api/assignments/:assignment_id/starter_file_groups/:id/create_folder`](#post-apiassignmentsassignment_idstarter_file_groupsidcreate_folder)  
[`DELETE   /api/assignments/:assignment_id/starter_file_groups/:id/remove_file`](#delete-apiassignmentsassignment_idstarter_file_groupsidremove_file)  
[`DELETE   /api/assignments/:assignment_id/starter_file_groups/:id/remove_folder`](#delete-apiassignmentsassignment_idstarter_file_groupsidremove_folder)  
[`GET      /api/assignments/:assignment_id/starter_file_groups/:id/download_entries`](#get-apiassignmentsassignment_idstarter_file_groupsiddownload_entries)  
[`GET      /api/assignments/:assignment_id/starter_file_groups`](#get-apiassignmentsassignment_idstarter_file_groups)  
[`POST     /api/assignments/:assignment_id/starter_file_groups`](#post-apiassignmentsassignment_idstarter_file_groups)  
[`GET      /api/assignments/:assignment_id/starter_file_groups/new`](#get-apiassignmentsassignment_idstarter_file_groupsnew)  
[`GET      /api/assignments/:assignment_id/starter_file_groups/:id/edit`](#get-apiassignmentsassignment_idstarter_file_groupsidedit)  
[`GET      /api/assignments/:assignment_id/starter_file_groups/:id`](#get-apiassignmentsassignment_idstarter_file_groupsid)  
[`PUT      /api/assignments/:assignment_id/starter_file_groups/:id`](#put-apiassignmentsassignment_idstarter_file_groupsid)  
[`DELETE   /api/assignments/:assignment_id/starter_file_groups/:id`](#delete-apiassignmentsassignment_idstarter_file_groupsid)  
  
[`GET      /api/assignments/:id/test_files`](#get-apiassignmentsidtest_files)  
[`GET      /api/assignments/:id/grades_summary`](#get-apiassignmentsidgrades_summary)  
[`GET      /api/assignments/:id/test_specs`](#get-apiassignmentsidtest_specs)  
[`POST     /api/assignments/:id/update_test_specs`](#post-apiassignmentsidupdate_test_specs)  
[`GET      /api/assignments`](#get-apiassignments)  
[`POST     /api/assignments`](#post-apiassignments)  
[`GET      /api/assignments/:id`](#get-apiassignmentsid)  
[`PUT      /api/assignments/:id`](#put-apiassignmentsid)  
[`DELETE   /api/assignments/:id`](#delete-apiassignmentsid)  


#### POST /api/users/create_or_unhide

Creates a new user or unhides a user if they already exist

##### Parameters

- `user_name` (string, required)
- `type` (string, required, one of: [admin, ta, student])
- `first_name` (string, required)
- `last_name` (string, required)
- `section_name` (string)
- `grace_credits` (integer)

##### CURL example

```sh
curl 'http://example.com/api/users/create_or_unhide.json' --data '{"user_name": "testuser", "type": "admin", "first_name": "test", "last_name": "user"}' -H "Content-Type: application/json" -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

When creating:

```json
{
  "code": "201",
  "description": "The resource has been created."
}
```

When unhiding:

```json
{
  "code": "200",
  "description": "Success"
}
```

#### PUT /api/users/update_by_username

Update a user's attributes based on their user_name as opposed to their id (use the regular update method instead)

##### Parameters

same as [PUT /api/users/:id](#put-apiusersid) but requires `user_name`

##### CURL example

```sh
curl -X PUT 'http://example.com/api/users/update_by_username.json' --data '{"user_name": "testuser","first_name": "new_name"}' -H "Content-Type: application/json"  -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### GET /api/users

Get all user information

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/users.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
[  
  {
    "id": 246,
    "user_name": "yyyy",
    "last_name": "asfda",
    "first_name": "sd",
    "grace_credits": 0,
    "type": "Ta",
    "hidden": false,
    "notes_count": 0
  },
  {
    "id": 247,
    "user_name": "testuser",
    "last_name": "user",
    "first_name": "new_name",
    "grace_credits": 0,
    "type": "Admin",
    "hidden": false,
    "notes_count": 0
  }
]
```

#### POST /api/users

##### Parameters

- `user_name` (string, required)
- `type` (string, required, one of: [admin, ta, student])
- `first_name` (string, required)
- `last_name` (string, required)
- `section_name` (string)
- `grace_credits` (integer)

##### CURL example

```sh
curl 'http://example.com/api/users.json' --data '{"user_name": "testuser", "type": "admin", "first_name": "test", "last_name": "user"}' -H "Content-Type: application/json" -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### GET /api/users/:id

Get user information for a single user

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/users/1.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "id": 1,
  "user_name": "a",
  "last_name": "admin",
  "first_name": "admin",
  "grace_credits": 0,
  "type": "Admin",
  "hidden": false,
  "notes_count": 0
}
```

#### PUT /api/users/:id

Update a single user

##### Parameters

- `user_name` (string)
- `type` (string, one of: [admin, ta, student])
- `first_name` (string)
- `last_name` (string)
- `section_name` (string)
- `grace_credits` (integer)

##### CURL example

```sh
curl -X PUT 'http://example.com/api/users/247.json' --data '{"first_name": "newuser2"}'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### DELETE /api/users/:id

Delete a user.

> :spiral_notepad: **Note**: currently, users cannot be deleted from MarkUs

##### Parameters

None

##### CURL example

```sh
curl -X DELETE 'http://example.com/api/users/247.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### PUT /api/grade_entry_forms/:id/update_grades

Update grades for a user on a grade entry form

##### Parameters

- `user_name` (string, required)
- `grade_entry_items` (list of lists, required)
	- [[column name (string), mark (integer)]]  

##### CURL example

```sh
curl -X PUT 'http://example.com/api/grade_entry_forms/8/update_grades.json' --data '{"user_name": "g9schuma", "grade_entry_items": [["Q1", 2], ["Q3", 6]]}'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### GET /api/grade_entry_forms

Get information about all grade entry forms

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/grade_entry_forms.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
[  
  {
    "id": 8,
    "short_identifier": "Quiz2",
    "description": "Class Quiz on Conditionals",
    "is_hidden": true,
    "show_total": false,
    "grade_entry_items": [
      {
        "id": 4,
        "name": "Q1",
        "out_of": 6
      },
      {
        "id": 5,
        "name": "Q2",
        "out_of": 7
      },
      {
        "id": 6,
        "name": "Q3",
        "out_of": 8
      }
    ]
  }
]
```


#### POST /api/grade_entry_forms

Create a new grade entry form

##### Parameters

- `short_identifier` (string, required)
- `description` (string, required)
- `date` (datetime string)
- `is_hidden` (boolean)
- `grade_entry_items` (list of hashes)
	- [{`name` (string, required), 
		`out_of` (integer, required),
		`bonus` (boolean, required)}]

##### CURL example

```sh
curl -X POST 'http://example.com/api/grade_entry_forms.json' --data '{"short_identifier": "Form3", "description": "3rd form", "grade_entry_items": [{"name": "Q1", "out_of": 2, "bonus": false}, {"name": "Q2", "out_of": 10, "bonus": true}]}'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### GET /api/grade_entry_forms/:id

Get grade information from a grade entry form (as csv data)

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/grade_entry_forms/8'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response

```csv
"",Q1,Q2,Q3
Out Of,6.0,7.0,8.0
c5anthei,1.0,5.0,3.0
c5bennet,"","",""
c5berkel,5.0,2.0,0.0
```

#### PUT /api/grade_entry_forms/:id

Update a grade entry form

##### Parameters

- `description` (string, required)
- `date` (datetime string)
- `is_hidden` (boolean)
- `grade_entry_items` (list of hashes)
	- [{`name` (string, required), 
		`out_of` (integer, required),
		`bonus` (boolean, required)}]

##### CURL example
```sh
curl -X PUT 'http://example.com/api/grade_entry_forms/12.json' --data '{"description": "4th form", "grade_entry_items": [{"name": "Q5", "out_of": 2, "bonus": false}]}'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### DELETE /api/assignments/:assignment_id/groups/:group_id/submission_files/remove_file

##### Parameters

- `filename` (string, required)

##### CURL example

```sh
curl -X DELETE 'http://example.com/api/assignments/1/groups/5/submission_files/remove_file.json' -F 'filename=About.md' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### DELETE /api/assignments/:assignment_id/groups/:group_id/submission_files/remove_folder

##### Parameters

- `folder_path` (string, required)

##### CURL example

```sh
curl -X DELETE 'http://example.com/api/assignments/1/groups/5/submission_files/remove_folder.json' -F 'folder_path=new/path' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```


#### POST /api/assignments/:assignment_id/groups/:group_id/submission_files/create_folders

Create a folder in the group's repository.

> :spiral_notepad: **Note**: file_path can contain a relative path from the assignment root directory.

##### Parameters

- `folder_path` (string, required)

##### CURL example

```sh
curl -X POST 'http://example.com/api/assignments/1/groups/5/submission_files/create_folders.json' -F 'folder_path=new/path/here' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "201",
  "description": "The resource has been created."
}
```


#### GET /api/assignments/:assignment_id/groups/:group_id/submission_files

Download a zip file containing all submission files for the given group

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/assignments/1/groups/5/submission_files'  -H "Authorization: MarkUsAuth myapikeyhere" -H "Content-Type: application/json"
```

##### Example Response


#### POST /api/assignments/:assignment_id/groups/:group_id/submission_files

Upload a file to the group's repository.

> :spiral_notepad: **Note**: filename can contain a relative path from the assignment root directory.

##### Parameters

- `filename` (string, required)
- `mime_type` (string, required)
- `file_content` (file data, required)

##### CURL example

```sh
curl -X POST 'http://example.com/api/assignments/1/groups/5/submission_files.json' --data-binary 'filename=About.md' --data-binary 'mime_type=text/plain' --data-binary 'file_content=@./About.md' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "201",
  "description": "The resource has been created."
}
```

#### GET /api/assignments/:assignment_id/groups/:group_id/feedback_files

Get info about all feedback files for this group

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/assignments/1/groups/5/feedback_files.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
[
  {
    "id": 13,
    "filename": "humanfb.txt"
  },
  {
    "id": 14,
    "filename": "machinefb.txt"
  }
]
```


#### POST /api/assignments/:assignment_id/groups/:group_id/feedback_files

Create a new feedback file for the given group

##### Parameters

- `filename` (string, required)
- `mime_type` (string)
- `file_content` (file data or string, required)

##### CURL example

```sh
curl -X POST 'http://example.com/api/assignments/1/groups/5/feedback_files.json' -F 'filename=feedback.txt' -F 'mime_type=text/plain' -F 'file_content="some content"'  -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "201",
  "description": "The resource has been created."
}
```


#### GET /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id

Get the content of a feedback file

##### Parameters

None

##### CURL example

```sh
curl 'http://example.com/api/assignments/1/groups/5/feedback_files/13.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

file content as a string

#### PUT /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id

Update the content or filename of a feedback file.

##### Parameters

- `filename` (string)
- `file_content` (file data or string)

##### CURL example

```sh
curl -X PUT 'http://example.com/api/assignments/1/groups/5/feedback_files/13.json' -F 'filename=feedback2.txt' -F 'mime_type=text/plain' -F 'file_content="some content"' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### DELETE /api/assignments/:assignment_id/groups/:group_id/feedback_files/:id

Delete a feedback file

##### Parameters

None

##### CURL example

```sh
curl -X DELETE 'http://example.com/api/assignments/1/groups/5/feedback_files/13.json' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
{
  "code": "200",
  "description": "Success"
}
```

#### GET /api/assignments/:assignment_id/groups/:group_id/test_group_results

Get automated test results for a given submission

##### Parameters

- `submission_id` (integer, required)

##### CURL example

```sh
curl 'http://example.com/api/assignments/1/groups/1/test_group_results.json?submission_id=9' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
[
  {
    "id": 1,
    "test_group_id": 1,
    "marks_earned": 0,
    "created_at": "2020-09-02T13:50:40.150-04:00",
    "updated_at": "2020-09-02T13:50:40.205-04:00",
    "time": 1493,
    "marks_total": 10,
    "test_run_id": 2,
    "extra_info": null,
    "error_type": null,
    "test_results": [
      {
        "id": 1,
        "name": "PyTA internet.py",
        "status": "fail",
        "marks_earned": 0,
        "output": "153 error(s)",
        "created_at": "2020-09-02T13:50:40.192-04:00",
        "updated_at": "2020-09-02T13:50:40.192-04:00",
        "marks_total": 10,
        "time": null,
        "test_group_result_id": 1
      }
    ]
  }
]
```

#### POST /api/assignments/:assignment_id/groups/:group_id/test_group_results

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id

Get one automated test result for a given submission

##### Parameters

- `submission_id` (integer, required)

##### CURL example

```sh
curl 'http://example.com/api/assignments/1/groups/1/test_group_results/1.json?submission_id=9' -H "Authorization: MarkUsAuth myapikeyhere"
```

##### Example Response

```json
  {
    "id": 1,
    "test_group_id": 1,
    "marks_earned": 0,
    "created_at": "2020-09-02T13:50:40.150-04:00",
    "updated_at": "2020-09-02T13:50:40.205-04:00",
    "time": 1493,
    "marks_total": 10,
    "test_run_id": 2,
    "extra_info": null,
    "error_type": null,
    "test_results": [
      {
        "id": 1,
        "name": "PyTA internet.py",
        "status": "fail",
        "marks_earned": 0,
        "output": "153 error(s)",
        "created_at": "2020-09-02T13:50:40.192-04:00",
        "updated_at": "2020-09-02T13:50:40.192-04:00",
        "marks_total": 10,
        "time": null,
        "test_group_result_id": 1
      }
    ]
  }
```


#### PUT /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/groups/:group_id/test_group_results/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```

#### GET /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/groups/:group_id/test_group_results/:test_group_result_id/test_results/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```

#### GET /api/assignments/:assignment_id/groups/annotations

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups/group_ids_by_name

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups/:id/annotations

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/groups/:id/add_annotations

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/groups/:id/add_members

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/groups/:id/create_extra_marks

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:assignment_id/groups/:id/update_marks

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:assignment_id/groups/:id/update_marking_state

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/groups/:id/remove_extra_marks

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/groups

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:assignment_id/groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```

#### GET /api/assignments/:assignment_id/starter_file_groups/:id/entries

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/starter_file_groups/:id/create_file

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/starter_file_groups/:id/create_folder

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/starter_file_groups/:id/remove_file

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/starter_file_groups/:id/remove_folder

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/starter_file_groups/:id/download_entries

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/starter_file_groups

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:assignment_id/starter_file_groups

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/starter_file_groups/new

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/starter_file_groups/:id/edit

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:assignment_id/starter_file_groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:assignment_id/starter_file_groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:assignment_id/starter_file_groups/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```

#### GET /api/assignments/:id/test_files

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:id/grades_summary

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:id/test_specs

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments/:id/update_test_specs

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### POST /api/assignments

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### GET /api/assignments/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### PUT /api/assignments/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```


#### DELETE /api/assignments/:id

##### Parameters

##### CURL example
```sh
```

##### Example Response

```json
```

