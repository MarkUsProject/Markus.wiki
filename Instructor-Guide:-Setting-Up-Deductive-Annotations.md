
## Table of Contents:
 - [What are Deductive Annotations?](#what-are-deductive-annotations)
 - [Setting up the annotation category](#setting-up-the-annotation-category)
 - [Setting up annotations](#setting-up-annotations)
 - [Other relevant wiki pages](#other-relevant-wiki-pages)


## What are Deductive Annotations?
Deductive annotations build on existing annotation functionality. They can be used to highlight parts of a submission and give specific comments. Additionally, deductive annotations have a mark deduction associated with them. When a deductive annotation is applied, the deduction is applied to the relevant mark. 

## Setting up the annotation category
You must have already created a flexible criterion to which you want to associate deductions from annotations. Deductive annotations must be grouped in an annotation category (accessible from the administrator settings of an assignment).

[[/images/deductive_annotations_gifs/get_to_settings.gif|Get to annotation settings for an assignment.]]

Once at the settings page, click on an existing annotation category, or create one. Under annotation category name, there will be a drop down selector for a flexible criterion. Select the criterion you wish to deduct marks from with annotations belonging to this category, and remember to save your choice. 

[[/images/deductive_annotations_gifs/select_criterion_for_category.gif|Select a criterion for an annotation category.]]

### Notes:
* Multiple annotation categories can be linked to the same criterion.
* Only flexible criteria can be linked to an annotation category, not rubric criteria or checkbox criteria.
* When changing an annotation category's associated criterion, the deductions for annotations in the category will be scaled according to the change in the maximum marks of the criteria.
* When first choosing a criterion for an annotation category that already has annotations, the pre-existing annotations will have their deduction values set to 0.0.
* To stop an annotation category from being associated with a flexible criterion, select the `None` option in the drop down.
:warning: **WARNING** _You will lose the deduction value for every annotation in the category, and marks that have been calculated with those deductions will no longer take into account those deducted points._
* You may **not** change the configuration for, or delete, an annotation category when deductive annotations of that category have been applied to released results. The input becomes disabled.

## Setting up annotations
Once an associated criterion has been selected, individual annotations can be configured to deduct points. In the annotation category settings pane, the list of annotations will now display a deduction value. This value can be changed by selecting a deduction value in the number field when editing the annotation. This input option also appears when creating a new annotation.

[[/images/deductive_annotations_gifs/edit_deduction_for_annotation.gif|Edit deduction for an annotation.]]

### Notes:
* Deduction values can be specified up to the second decimal point.
* Deduction values can be between 0 and the maximum mark of the criterion (inclusive).
* You can create new deductive annotations for an assignment with released marks, but you will not be able to apply those annotations to released results (as is usual with regular annotations).
* The deduction input will be disabled for annotations which have been applied to released results, and trying to edit the content of those annotations will not work (a disclaimer will appear).

## Other relevant wiki pages:
* [Instructor Guide: Annotations Tab](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Annotations-Tab)
* [Uploading/downloading annotation categories](https://github.com/MarkUsProject/Markus/wiki/Importing-and-Exporting-Data)
* [Using deductive annotations](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Marking-with-Deductive-Annotations)

