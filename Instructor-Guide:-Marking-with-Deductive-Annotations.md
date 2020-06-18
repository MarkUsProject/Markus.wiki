## Table of Contents:
 - [Deductive annotations in the interface](#deductive-annotations-in-the-interface)
 - [Applying deductive annotations and creating on the fly annotations](#applying-deductive-annotations-and-creating-on-the-fly-annotations)
 - [Overridden deductive annotations](#overridden-deductive-annotations)
 - [Other relevant wiki pages](#other-relevant-wiki-pages)

## Deductive annotations in the interface
Deductive annotations appear in the marking interface similarly to regular annotations, with a few key differences. Annotation categories that are linked to flexible criteria display their criterion's name in square brackets after their own name in the annotation categories panel. When the drop down is selected for those categories which have associated criteria, each annotation option has a red deduction value to the right of it, with the exception of annotations that have a value of zero for their deduction.

![selecting_an_annotation](https://media.giphy.com/media/d9N3Dlt643pQ9vthYj/giphy.gif)

Deductions from annotations will be listed below the value for the mark they correspond to, with the exception of deductions that have a zero value.

IMAGE from SDD

## Applying deductive annotations and creating on the fly annotations
Applying a pre-existing deductive annotation is as easy as applying regular annotations. Simply select an area of the submission, and then choose an annotation from one of the categories with a criterion.

![applying a deductive annotation](https://media.giphy.com/media/kEc4RTFWxuHA2ov66S/giphy.gif)

When creating an on-the-fly annotation, a user marking the result can select to attribute the annotation to an annotation category with a criterion. This annotation will have a default deduction value of zero which will only be changeable in the assignment's annotation settings page.

![creating on the fly annotations](https://media.giphy.com/media/Wmo5VDehK4iXUs4Je6/giphy.gif)

If deductive annotations have been applied to a result, they will appear along with other annotations in the annotations table for that result. A new column will be present, which lists the deduction value and criterion it deducts from. This column is searchable by any combination of criterion/deduction value. (this column will also be visible to students viewing their results)

![annotation_table_with_deduction_column](https://media.giphy.com/media/KCMXyp6EFoTfcJLiKH/giphy.gif)

## Overridden deductive annotations
Sometimes, the user marking a result may want to override the automatically calculated mark value. (perhaps because they applied a particular deductive annotation to several instances of a problem in the submission, but only want to penalize the student once). In the UI listing for the mark, the user can manually input a grade as usual. When this is done, a button **`Revert to automatic deductions`** will appear above the mark, and the list of deductions below the mark will be prepended with "(Overridden)". From that point on, applying deductive annotations will no longer affect the mark (even though they will still be listed).

![overriding deductive annotations](https://media.giphy.com/media/iI58recrlewWEdNVO9/giphy.gif)

### Notes:
* Inputting a mark before deductive annotations have been applied will be treated as a decision for the mark value that overrides automatic deductions, but the usual **`Delete mark`** button will appear until deductive annotations have been applied, at which point it will be replaced by the **`Revert to automatic deductions`** button.
* Overriding a mark to an empty value when deductive annotations have been applied is possible.
* Whenever a mark has no value and there are no deductive annotations, MarkUs will favour the automatic deductions as the mark if they are applied.

## Other relevant wiki pages:
* [Setting up deductive annotations](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide:-Setting-Up-Deductive-Annotations)


