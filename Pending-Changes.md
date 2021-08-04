# PR #5339

Add to the [Tester Types section of the Automated Testing page](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Assignments--Automated-Testing#tester-types)

#### Jupyter

 - **Python version**: When you select a Jupyter tester, you will be asked to specify a Python version. MarkUs currently supports Python versions 3.6+.

 - **Package requirements:** In this section you may specify additional [PyPi](https://pypi.org/) packages required by your tests. The regular `pip install` syntax is supported. Use a space to separate different packages.
   > :arrow_forward: **EXAMPLE:** `hypothesis>=5.29 pandas==1.0.0 pygame`

 - **Test files**: The Jupyter tester works by taking two notebook files and merging their cells before running the merged notebook and executing the tests described in the merged file. Select one of your uploaded test files in the "Test file" dropdown and fill in the "Student file" input with the name of the file that students will submit that should be merged with the "Test file". Both files should be jupyter notebook files with a ".ipynb" extension.

   Files are merged by finding cells in the "Test file" and replacing them with cells that _have the same id_ in the "Student file". For more details, see the `merge` function from the `notebook_helper` package [here](https://github.com/MarkUsProject/autotest-helpers/tree/main/notebook_helper#merger).

   > :warning: **WARNING:** [Cell ids](https://nbformat.readthedocs.io/en/latest/format_description.html#cell-ids) are only fully supported in jupyter notebooks from nbformat version 4.5. If your notebooks have a "nbformat" value <4 or a "nbformat" value of 4 and a "nbformat_minor" value of < 5, this tester will fail.

   In order to ensure that the cell ids in the student submission file match those of the test file we recommend distributing files and writing tests in the following manner:

   1. Create a jupyter notebook to distribute to the students as a starter file. Make it clear where each question starts and stops and provide pre-existing cells to fill answers in if possible.
   2. Before distributing the file to the students, make the cells in the starter file non-deletable by setting the "deletable" value in the cell's metadata to false (https://nbformat.readthedocs.io/en/latest/format_description.html#cell-metadata). This will discourage students from deleting these cells. You can also choose to make certain cells not editable by changing the "editable" value instead.
   3. Distribute the notebook to your students.
   4. Take a copy of the same notebook you distributed and add new test cells to this notebook. The notebook will be executed in order so test cells for a given question should be added below the cells that students will fill in for that same question.

   To indicate that a cell is a test cell, the first line of the cell should be a comment where the first word of the comment is "test". The rest of the comment can be a description of the test or be blank. The rest of the cell should contain test code. A test will fail if an error is raised, and will pass if no error is raised (the same rules when writing test functions for [pytest](https://docs.pytest.org/) tests. For example, the following cell is a test that will fail:

   ```py
   # test that 1 equals 2
   assert 1 == 2
   ```

   You can choose to run an additional test by selecting the "Test that files can be merged" checkbox. This will validate that the "Test file" and "Student file" that you have selected can be successfully merged using the [`check`](https://github.com/MarkUsProject/autotest-helpers/tree/main/notebook_helper#merger) function. If the two files can be successfully merged, the autotester reports a successful test, otherwise it reports a failed test. If the "Test that files can be merged" checkbox is not selected, this test will not be run. Either way, the autotester will _try_ to merge the files and report the results.


   > 🗒️ **NOTE**: If you wish to write more complex test with jupyter notebooks than can be supported by merging notebooks we recommend using the Python tester to write unit tests. In order to import jupyter notebooks as python modules use the [notebook_importer](https://github.com/MarkUsProject/autotest-helpers/tree/main/notebook_importer) package.
      

# PR #5358

Remove [Set up nbconvert virtual environment](https://github.com/MarkUsProject/Markus/wiki/Installation#7-set-up-nbconvert-virtual-environment)

Replace [create python virtual environment and download required packages](https://github.com/MarkUsProject/Markus/wiki/Installation#3-create-python-virtual-environment-and-download-required-packages):

3. create python virtual environment and download required packages

MarkUs uses python3 to display jupyter notebooks as well as to perform optical character recognition (OCR) on scanned exams. To install these python dependencies, create a python3.X virtual environment (we recommend using at least python 3.6) and then use `pip` to install all packages specified in the `requirements.txt` file. This virtual environment can be installed anywhere, in this example it is created at `/some/dir/venv`

```sh
python3 -m venv /some/dir/venv
/some/dir/venv/bin/pip install -r requirements.txt 
```

Then update the settings to tell MarkUs the location of the `bin` subdirectory of your virtual environment by updating the [settings](https://github.com/MarkUsProject/Markus/wiki/Configuration#settings)

```yaml
python:
  bin: /some/dir/venv/bin
```

# PR #5358 (step 2)

On the [settings page](https://github.com/MarkUsProject/Markus/wiki/Configuration#settings):

Remove the following keys:

```yaml
scanned_exams:
   python:
nbconvert:
```

Add the following keys:

```yaml
python:
   bin: # location of the bin subdirectory of the python3 virtual environment where python dependencies are installed 
```

# PR #5352

On the [settings page](https://github.com/MarkUsProject/Markus/wiki/Configuration#settings):

Add the following keys:

```yaml
pandoc: # path to the pandoc executable
```

# PR #5449

Replace 'images/starter-files-rules.png' with 'images/starter-files-rules-pending.png'.

On the [starter files page](https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Assignments--Starter-Files), add the following section:

## Download example starter files

Students will be able to download the starter files according to the starter file rules you have set on this page. If you would like to download an example of these starter files, click the "Download starter files example" link (in the "Starter File Assignment Rules" section).

Note that if the rules that you have chosen involve randomly assigning files, each time you click the link you may get different files.
