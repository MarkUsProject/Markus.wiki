## Table of Contents:
 - [Deductive annotations in the interface](#deductive-annotations-in-the-interface)
 - [Applying deductive annotations and creating on the fly annotations](#applying-deductive-annotations-and-creating-on-the-fly-annotations)
 - [Overridden deductive annotations](#overridden-deductive-annotations)
 - [Other relevant wiki pages](#other-relevant-wiki-pages)

## Deductive annotations in the interface
Deductive annotations appear in the marking interface similarly to regular annotations, with some differences. Annotation categories that are linked to a flexible criterion display their criterion's name in square brackets after their own name in the annotation categories panel. When the drop down is selected for those categories which have an associated criterion, each annotation option has a red deduction value to the right of it, with the exception of annotations that have a value of zero for their deduction.

[[/images/deductive_annotations_gifs/drop_down_marking.gif|Selecting an annotation in the dropdown.]]

Deductions from annotations are listed below the value for the mark they correspond to, with the exception of deductions that have a zero value.

[[/images/mark_with_deductions_list.png| width = 400px | alt = A mark with deductions listed below it.]]

Clicking on a deduction in the list under the mark value will take you to the annotation which results in that deduction.

[[/images/deductive_annotations_gifs/scroll_to_annotation.gif|Hyperlinked deductions]]

## Applying deductive annotations and creating on the fly annotations
To apply a pre-existing deductive annotation, select an area of the submission, then choose an annotation from one of the categories with a criterion.

[[/images/deductive_annotations_gifs/apply_annotation.gif|Applying an annotation.]]

When creating an on-the-fly annotation, you can select to attribute the annotation to an annotation category with a criterion. This annotation will have a default deduction value of zero, which will only be changeable in the assignment's annotation settings page.

[[/images/deductive_annotations_gifs/creating_on_the_fly.gif|Creating an "on-the-fly" annotation]]

If deductive annotations have been applied to a result, they will appear in the annotations table for that result. A new column will be present, which lists the deduction value and criterion the annotation deducts from. This column is searchable by criterion or deduction value. (this column is also visible to students viewing results)

[[/images/deductive_annotations_gifs/annotation_table.gif|Annotation table with deduction column.]]

> :spiral_notepad: **NOTE:** TAs that have been assigned criteria will not be able to apply, edit, or delete deductive annotations that do not belong to their assigned criteria.

## Overridden deductive annotations
Sometimes, you may want to override the automatically calculated mark value. (perhaps because you applied a particular deductive annotation to several instances of a problem in the submission, but only want to penalize the student once). An overridden mark is a mark which would normally be calculated from applied deductive annotations, but was manually set by a user. In the mark input for the mark, you can manually input a grade as usual. When this is done, a button **`Revert to automatic deductions`** will appear above the mark. From that point on, applying deductive annotations will no longer affect the mark (even though they will still be listed).

[[/images/deductive_annotations_gifs/overriding_mark.gif|Overriding deductive annotations]]

### Notes:
* Inputting a mark before deductive annotations are applied will be treated as an overridden mark, but the usual **`Delete mark`** button will appear until deductive annotations are applied, at which point it will be replaced by the **`Revert to automatic deductions`** button.
* Overriding a mark to an empty value when deductive annotations have been applied is possible.

## Other relevant wiki pages:
* [Setting up deductive annotations](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-Up-Deductive-Annotations)


