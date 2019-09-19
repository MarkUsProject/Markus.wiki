# Setting Up a Marking Scheme

## Table of Contents:
 - [Initial Setup](#initial-setup)
 - [Criterion Types](#criterion-types)
     - [Editing Window](#editing-window)
     - [Flexible Type](#flexible-type)
     - [Checkbox Type](#checkbox-type)
     - [Rubric Type](#rubric-type)
 - [Reordering Criteria and Visibility](#reordering-criteria-and-visibility)
     - [Reordering Criteria](#reordering-criteria)
     - [Visibility](#visibility)
 - [Learn More](#learn-more)

## Initial Setup
To set up a marking scheme for an assignment, navigate to the "Marking Schemes" tab of the assignment you wish to modify: 
![Marking Scheme](https://user-images.githubusercontent.com/50387112/58915239-8e584a00-86ee-11e9-8987-462a19ee4c5f.png)  

The MarkUs software allows you to add one (or many) criterion by which you would like the assignment to be evaluated. Initially, after you've first created the assignment, there will be no criteria in the "Marking Scheme" table. To add your first criterion, simply click on the "New Criterion" link on the top right hand side of the page!   
![New Criterion](https://user-images.githubusercontent.com/50387112/58971135-cad88400-8788-11e9-9799-ce6fdd101c0d.png)

This will open up the default criterion editor and you will be asked to input the name of your criterion. 
Below the name field, is the "Maximum mark" box which can be set to any value greater than 0.  

> :spiral_notepad: **NOTE:**  The "Maximum mark" field will only accept fractional numbers to a precision of 1 decimal place (ex 2.4 is fine but 2.42 is not).  

Finally, you must select a criterion type for your criterion. The three types that you may choose from are the are [Rubric Type](#rubric-type), the [Flexible Type](#flexible-type), or the [Checkbox Type](#checkbox-type). Each of these three types will be discussed in the following section but for now select the flexible type and click save:  
![Save Criterion](https://user-images.githubusercontent.com/50387112/58969391-a038fc00-8785-11e9-817d-77054f280b55.png)

Once you've hit save, your first criterion will be visible in the criterion table of the marking scheme on the the left: 
![Criterion Table](https://user-images.githubusercontent.com/50387112/58970006-949a0500-8786-11e9-9c3a-37a4d9620012.png)

Once a criterion has been created you may click on its name to open the editing window: 
![Criterion Name](https://user-images.githubusercontent.com/50387112/58970776-14749f00-8788-11e9-82e3-24053e45fbb7.png) 

## Criterion Types
There are 3 different criterion types: rubric type, flexible type and checkbox type. To access the features of each type, you must first create a criterion, select a type and open up the criterion editing window (see [Initial Setup](#initial-setup)).

### Editing Window
When the criterion editing window is opened for any type, it will look similar to this example:
![Flexible Type Edit](https://user-images.githubusercontent.com/50387112/58974616-c617ce00-8790-11e9-87fd-7ce0ee150e27.png)

 - At the top you can see the name of the selected criterion. The type of the criterion is specified in parentheses (in this case the flexible type is pictured).
 - The name and maximum mark can always be changed in their respective boxes at the top of the window.

 - Below these you may see all the required files listed for the assignment. If you wish to change a required file or add a new one please see the "[Modifying an Assignment After Creation](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-up-an-Assignment#modifying-an-assignment-after-creation)" section of the "[Setting Up an Assignment](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-up-an-Assignment#setting-up-an-assignment)" page.

 - A description of the criterion may be added in the "Description" box (HTML supported).

 - At least one of the two "Visibility" boxes must be selected.
     - The "Make visible to teaching assistants" box should be selected if you want the criterion to be available to your TAs for marking. Note that if you do not have any TAs or you wish to grade this assignment yourself using this criterion, this box must still be selected.
     - The "Make visible to peer reviewers" box should be selected if you want the criterion to be available to students for grading each other's assignments. For more information on peer review, please see the "[Peer Review](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Peer-Review#peer-review)" section of the instructor guide.

 - When you are satisfied with your criterion, click the save button to save your changes!
 - If you wish to delete a criterion, simply click the delete button at the top right hand side of the page (don't worry if you hit delete by accident as you will be prompted to confirm deletion once selected).

### Flexible Type
The flexible criterion type allows graders to manually insert a mark for that criterion. The following is an example of a flexible criterion type that a grader might see:  
![Professionalism](https://user-images.githubusercontent.com/50387112/58977553-fd3dad80-8797-11e9-8281-b832e44f37a8.png)  

The title of the criterion is at the top with the description underneath. The grader may select any value to be entered into the mark box. Note that the box will turn red if the entered mark exceeds the maximum value specified however it will NOT provide any warning if a negative value is entered.

### Checkbox Type
The checkbox criterion type allows graders so select either 'Yes' or 'No' depending on if the criterion was met. The following is an example of a flexible criterion type that a grader might see:  
![Readme File](https://user-images.githubusercontent.com/50387112/58978506-f31cae80-8799-11e9-9770-f56ff29cd1f7.png)


### Rubric Type
The rubric criterion type allows graders to select a level depending on on the ones specified. When you open the criterion editing window for a rubric type, it will have all the same fields as specified in the "[Editing Window](#editing-window)" section as well as one extra one, which will allow you to edit the rubric:  
![Code Functionality Edit Window](https://user-images.githubusercontent.com/50387112/58978942-eea4c580-879a-11e9-9835-90243b7cd7d1.png)

The above image has the rubric editing section boxed in red (note that it continues all the way down to Level 4). This section allows you to specify the title of each level as well as a description for each one. The number of levels cannot be changed, however if a level description is left blank then it can indicate to a grader to not use this level.

The following is an example of a rubric criterion type that a grader might see:  
![Code Functionality Grader View](https://user-images.githubusercontent.com/50387112/58979859-fd8c7780-879c-11e9-9918-43171b90cf0f.png)

Notice that MarkUs automatically fills in the numerical grade for each level once you specify a maximum grade. A rubric criterion type will allow the grader to select one and only one of the level options in the rubric.

## Reordering Criteria and Visibility

### Reordering Criteria
If you wish to reorder criteria you can do so by clicking and dragging the grey squares that appear on the left hand side of each row:  
![Moving criterion 1](https://user-images.githubusercontent.com/50387112/59234919-e0044700-8bbc-11e9-80c5-7f5a97741500.png)

Performing the above action should result in the table looking like this:  
![Moving criterion 2](https://user-images.githubusercontent.com/50387112/59235257-4b9ae400-8bbe-11e9-954f-725ba03820fc.png)

### Visibility
Once you've chosen the visibility of your criterion a small icon will be visible under the "Visibility" column of the marking scheme that represents the type you chose:  
![Visibility 3](https://user-images.githubusercontent.com/50387112/59235188-1098b080-8bbe-11e9-9888-364887a35023.png)

## Learn More
If you wish to learn more about how to grade an assignment (and about how your criterion changes affect what the graders can see and do) check out the "[Marking an Assignment](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-an-Assignment#marking-an-assignment)" page.


# TODO
 - [x] table of contents
 - [x] edit
 - [x] add stuff about ordering criteria and visibility indicators (icons)


