## Submitting Work for an Assessment

To submit work for an assessment, first select the assignment from the table on the Home page.

### Submit on the website

Navigate to the Submissions page by clicking the "Submissions" tab. From this page, you should be able to upload and download files using the [file manager](./General-usage#using-the-file-manager).

You can also view a preview of the files you have already submitted by selecting the file on the file manager table. 

![File Manager](./images/student-file-manager.png)

If you are missing some required files, a list of missing required files will be included as a warning at the top of the page. 

![Missing Required Warning](./images/student-missing-required-warning.png)

### Submit through version control (git)

If your instructor has enable submission through version control you will see a section called "Group repository URL" on the Assignment page. You may use this url to clone your repository for the given assignment. 

The repository will have the following structure:

```
group_name/
├── markus-hooks/
│   └── ...
├── assignment1/
│   └── some_file.txt
└── assignment_other/
    └── other_file.py
```

Where:

-  `group_name` is the name of your group for this assignemnt. 
- `markus-hooks` is a directory containing git hooks used by MarkUs, do *not* modify this directory or its content.
- all other directories are named after assignments available to your group. In this case, the assignments are named `assignment1` and `assignment_other`.

> :warning: **Warning:** You may only add/remove/modify files in the assignment subdirectories. Any commits that contain changes to any other file will be rejected by MarkUs when pushed.

<br/>
> :arrow_forward: **EXAMPLE:**
> To submit a file to `assignment_other`, create a file in the `assignment_other/` subdirectory and push the changes back to MarkUs.
