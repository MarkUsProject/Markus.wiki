## PR #5208

Add settings options:

```yml
rails:
  action_mailer:
     sendmail_settings: (required if delivery_method == sendmail) hash containing sendmail settings 
     smtp_settings: (required if delivery_method == smtp) hash containing smtp settings
     file_settings: (required if delivery_method == file) hash containing file settings
  action_controller:
     perform_caching: boolean indicating whether to enable fragment caching (enable this for production only)
```

Remove settings options:

```yml
action_controller:
  relative_url_root:
```

## PR #5186

New Page (under Developer Guide): "Security Guide"

### About

When developing code for MarkUs, a priority should always be to make the code as secure as possible. As a Ruby on Rails application, MarkUs uses a lot of the built-in security features that Rails offers. Whenever developing code for MarkUs, please read and follow the [Securing Rails Applications guide](https://edgeguides.rubyonrails.org/security.html). 

Please see below for MarkUs specific security approaches: 

#### Cross-Site Request Forgery (CSRF)

- Make sure that `protect_from_forgery with: exception` is set for all routes and the `csrf_meta_tags` are set for all views.

#### File Upload

- All files uploaded by users should have their filename and filepath sanitized so that files are only written to disk in approved locations.
- Files should be written to disk with minimal permissions (ie. do not make uploaded files executable!)

#### Input Validation

- User input (eg. form fields) should always be validated in both the browser and again when the request is received by the server.
- In the browser, use [client-side form validation](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation).
- Use validations on model attributes on the server side. In some cases, additional input validation may be required in controller methods as well.

#### Content Security Policy (CSP) Headers  

MarkUs uses content security policies (CSP) help prevent XSS and CSS injection attacks and are defined in `content_security_policy.rb` initializer file using Rails' [CSP DSL](https://edgeguides.rubyonrails.org/security.html#content-security-policy).

In some cases, MarkUs depends on external code that violates it's CSP. In these cases, it is may be necessary to temporarily override these policies for specific routes. Avoid this if at all possible by using dependencies that do not violate the CSPs outlined in `content_security_policy.rb` but if you absolutely have to:

- Only change the policies for the routes that require it. For example, do not change a policy for all routes in a controller if the change is only necessary for one or two routes.
- Change the policies so that they ensure the maximum amount of protection. For example, do not permit content from all https sources if only content from a single url is required.

##### Writing code to comply with CSP

MarkUs' CSP do not permit certain elements to appear in the DOM as they pose a security risk. Please see below for alternative (more secure) ways of writing html and js code:

- Do not include inline style attributes in DOM elements. Make sure all styling is done in css files:

```
// DO NOT DO THIS
<div id="some-id" style="display: none"/>
```

```
// DO THIS

<div id="some-id"/> // in the .html file

#some-id {          // in the .css file
  display: none;
}

```

- Do not include javascript as a string in onclick/onchange/etc. attributes. Instead add event listeners in a javascript file.

```
// DO NOT DO THIS

<a href='#' id="open-something" onclick="openthething(); return false;"/>
```

```
// DO THIS

<a href='#' id="open-something"/>  // in the .html file

$(function() {                    // in the .js file
  $('#open-something').click(function(event) {
    openthething();
    event.preventDefault();
  })
})
```

- Do not add styles in html files using `<style>` tags:

```
// DO NOT DO THIS

<style>             // in an .html file
  #some-id {          
    display: none;
  }
</style>
```

```
// DO THIS

#some-id {          // in a .css file
  display: none;
}
```

- Do not add javascript to html files using `<script>` tags:

```
// DO NOT DO THIS

<script>            // in an .html file
  function add_things(x, y) {
    return x + y
  }
</script>
```

Move all javascript into .js files instead and include it in `html.erb` files with `javascript_include_tag nonce: true`. If you absolutely have to include javascript in `<script>` tags, make sure that their nonce value is set:

```
// DO THIS

<%= javascript_tag nonce: true do %>   // in an .html.erb file  
  function add_things(x, y) {
    return x + y
  }
<% end %>
```

Nonce values are single-use hashes (they are different for every request) that the browser uses to ensure that the scripts included in the DOM are permitted (not injected by some attacker).

## PR #5191

Add to the Configuration.md page:

```yml
rails:
  force_ssl: # boolean indicating that all traffic must be sent over ssl
```

## PR #5199

Replaces: https://github.com/MarkUsProject/Markus/wiki/Installation#setting-up-markus-as-a-git-ssh-server
This should supersede changes made by #5094 (below)
Remove: `permission_file:` from Configuration.md page
Remove: `git_shell` from Configuration.md page

To enable key pair uploads and to allow the server running MarkUs to handle git requests over ssh:

Set the following setting:

```yaml
enable_key_storage: true
```

For the rest of the setup we will assume the following settings:

```yaml
repository:
  storage: /MarkUs/data/prod/repos
```

and that you're running MarkUs on a server named `markus.example.edu`.

1. Make sure the required packages are installed:

```sh
$ apt-get install openssh-server git
```

2. Create a user to serve the repositories (typically this user is named `git`).

```sh
$ useradd -m -s /bin/bash git
```

This user should have read/write access to all git repositories stored in `/MarkUs/data/prod/repos` and read access to the `.authorized_keys` and `.access` files stored in the same folder. You can skip this step if you want to use the same user that runs the MarkUs web server since that user will be the owner of all repositories created by MarkUs. 

3. Update the config settings so that MarkUs knows where to find the `markus-git-shell.sh` wrapper script. By default, this script is located in the `lib/repos` subdirectory but if you move it elsewhere make sure that the config file is updated accordingly.

```sh
repository:
  markus_git_shell: /Markus/lib/repos/markus-git-shell.sh
```

See the documentation in the `markus-git-shell.sh` script for more details on what this script is used for.

Note: if you have multiple MarkUs instances running on a single server, they can all use the same `markus-git-shell.sh` script.

4. Update the sshd configuration file (usually `/etc/ssh/sshd_config`) by appending the following:

```sh
Match User git
 PermitRootLogin no
 AuthorizedKeysFile none
 AuthorizedKeysCommand /MarkUs/lib/repos/authorized_key_command.sh
 AuthorizedKeysCommandUser git
```

This will create a special set of rules for your new user (in this case `git`). The important field here is:

`AuthorizedKeysCommand`: the path to the `authorized_key_command.sh` file. By default, this script is located in the `lib/repos` subdirectory but if you move it elsewhere make sure that the sshd config file is updated accordingly.

The other fields are recommended for security reasons but not strictly necessary.

See the documentation in the `authorized_key_command.sh` script for more details on what this script is used for.
Note: if you have multiple MarkUs instances running on a single server, they must all use the same `authorized_key_command.sh` script.

Note that you may have to change the ownership of the `authorized_key_command.sh` file to the user that runs sshd (usually root) and the permissions as follows:

```sh
$ chown root:root /MarkUs/lib/repos/authorized_key_command.sh
$ chmod 655 /MarkUs/lib/repos/authorized_key_command.sh
```

5. Set environment variables in `/home/git/.ssh/rc`

Both the `authorized_key_command.sh` and `markus-git-shell.sh` files require certain environment variables to be set when run. To ensure that these variables are set properly when logging in over ssh, both scripts source a file located in the home directory of the new user you created in `.ssh/rc` (see the documentation in either `authorized_key_command.sh` or `markus-git-shell.sh` for more details). If you want these scripts to source a different file, you must edit those two scripts directly.

The following environment variables should be set by sourcing the `.ssh/rc` file:

`MARKUS_LOG_FILE`: a path to a file on disk to write log output to. This variable is optional and if not set, no logs will be written

`GIT_SHELL`: a path to the `git-shell` executable that comes with the `git` package. Usually this is `/usr/bin/git-shell` but that might vary depending on your installation of `git`. This variable is required.

`MARKUS_REPO_LOC_PATTERN`: a string that is used to specify where to find a given repository on disk. If this string contains `'(instance)'`, then the `'(instance)'` will be replaced with the relative url root for a given MarkUs instance. This variable is required.
For example, if you have multiple MarkUs instances on a server and their git repositories are stored in:

```
/Markus/csc108/data/prod/repos
/Markus/csc209/data/prod/repos
```

Then you should set the `MARKUS_REPO_LOC_PATTERN` to `'/Markus/(instance)/data/prod/repos'` so that if a user requests the `group_123.git` repository for the `csc108` instance, then these scripts will know to actually look for it at `/Markus/csc108/data/prod/repos/group_123.git`

6. Start the sshd service:

```sh
$ /usr/sbin/sshd
```

7. Set remaining config option:

```yaml
repository:
  ssh_url: git@markus.example.edu
```

OR if you're using a relative url root make sure to include it:

```yaml
repository:
  ssh_url: git@markus.example.edu/csc108
```


## PR #5132

Remove second bullet point about repos from: https://github.com/MarkUsProject/Markus/wiki/Instructor-Guide--Importing-and-Exporting-Data#groups 

## PR #5131

Add a new page "Grades Summary" for instructors. Note how averages and medians are calculated for assessments:

- For assignments, these statistics are calculated for all complete groupings, whether or not the grouping's marks have been released. When there is a completed remark request, only the remark request grade is counted in the statistics. These statistics count each grouping once, even if there are multiple students in the grouping.
- For marks spreadsheets, these statistics count all *active* students that have at least one grade in a column, whether or not the marks have been released. Put another way, the only students that are ignored are the ones that are inactive, or have an entirely blank row (no marks entered).

## PR #5099

Remove: `hooks:` and `client_hooks:` from Configuration.md page

## PR #5094

Replaces: https://github.com/MarkUsProject/Markus/wiki/Installation#setting-up-markus-as-a-git-ssh-server
Remove: `permission_file:` from Configuration.md page

## setting up MarkUs as a git ssh server

To enable key pair uploads and to allow the server running MarkUs to handle git requests over ssh:

Set the following setting:

```yaml
enable_key_storage: true
```

For the rest of the setup we will assume the following settings:

```yaml
repository:
  storage: /MarkUs/data/prod/repos
```

and that you're running MarkUs on a server named `markus.example.edu`.

1. Make sure the required packages are installed:

```sh
$ apt-get install openssh-server git
```

2. Create a user to serve the repositories (typically this user is named `git`)

```sh
$ useradd -m -s /bin/bash git
```

3. Put the `markus-git-shell.sh` script on the the new user's PATH and make it executable:

```sh
$ cp /MarkUs/.dockerfiles/markus-git-shell.sh /usr/local/bin/markus-git-shell.sh
$ chown git:git /usr/local/bin/markus-git-shell.sh
$ chmod 700 /usr/local/bin/markus-git-shell.sh
```

4. Make symlinks of all relevant files so that the git user knows where to serve git repositories from and who is authorized to access which repositories:

If your MarkUs instance does not use a relative url root:

```sh
$ ln -s /Markus/data/prod/repos/ /home/git/
```

OR if your instance uses a relative url root (ex: csc108/)

```sh
$ ln -s /Markus/data/prod/repos/bare/ /home/git/csc108/
```

5. Tell the sshd daemon where to find these commands using the `AuthorizedKeysCommand` directive:

First set the permissions for the command file. Note that this file can be moved anywhere on the file system first if you would prefer to move it out of the `.dockerfiles` directory. However, it must be root owned and cannot be writable by anyone other than the owner.

```sh
$ chown root:root /MarkUs/.dockerfiles/authorized_key_command.sh
$ chmod 655 /MarkUs/.dockerfiles/authorized_key_command.sh
```

Now run the following to append to `/etc/ssh/sshd_config` and set special configuration options when accessing ssh as the `git` user. If you moved the `authorized_key_command.sh` in the previous step, make sure to change the path below as well.

```sh
printf "Match User git\n\
 PermitRootLogin no\n\
 AuthorizedKeysFile none\n\
 AuthorizedKeysCommand /MarkUs/.dockerfiles/authorized_key_command.sh %%h\n\
 AuthorizedKeysCommandUser git\n"\
>> /etc/ssh/sshd_config
```

6. Start the sshd service:

```sh
$ /usr/sbin/sshd
```

7. Set remaining config option:

```yaml
repository:
  ssh_url: git@markus.example.edu
```

OR if you're using a relative url root make sure to include it:

```yaml
repository:
  ssh_url: git@markus.example.edu/csc108
```


## PR #5061

New page: Configuration.md

### Configuration Settings

Custom configuration settings for MarkUs can be set by adding a `config/settings.local.yml` file.
Values in this file are described below and will override any default values.


#### Default Values

To show the default values for your environment, run the following command in the root directory of the installed MarkUs instance:

```sh
echo 'puts JSON.parse(Settings.to_json).to_yaml' | bundle exec rails console
```

#### Settings

All values under the `rails:` key are used to set the `Rails.configuration` object when the app starts. 

For example, the `queue_adapter` option sets `Rails.configuration.queue_adapter`, and `asset_host` sets `Rails.configuration.action_mailer.asset_host`. For full details see [Rails Guides](https://guides.rubyonrails.org/configuring.html)

```yaml
rails:
  time_zone: # time zone string (supported by ActiveSupport::TimeZone)
  active_job:
    queue_adapter: # queue adapter name (supported by ActiveJob::QueueAdapters)
  assets:
    prefix: # relative path from the rails root to write compiled assets to
  active_record:
    verbose_query_logs: # boolean indicating whether to write verbose query logs
  session_store:
    type: # session store name (supported by ActionDispatch::Session)
    args: # hash of arguments used to initialize the session store class (this may vary by type)
  action_mailer:
    delivery_method: # action mailer delivery method (supported by ActionMailer::Base)
    default_url_options:
      host: # mail server host
    asset_host: # mail asset host
    perform_deliveries: # boolean indicating whether to send mail or not
    deliver_later_queue_name: # name of queue used to send mail as a background job
  cache_classes: # boolean indicating whether classes should be reloaded if they change 
  eager_load: # boolean indicating whether to eager load namespaces
  consider_all_requests_local: # boolean indicating whether to display detailed debugging information on an error
  hosts: # (optional) list of hosts to allow when checking for Host header attacks (if empty, no checks are made)
  log_level: # log level
  active_support:
    deprecation: # string indicating where to write deprecation warnings
  cache_store: # cache store name
  action_controller:
    relative_url_root: # relative url root for this MarkUs instance
queues:
  default: # name of the queue to use as default for background jobs (see "Additional Queue Names" below)
redis:
  url: # url of a running redis service
course_name: # the name of the course using this MarkUs instance
validate_file: # absolute path to the validation script used to validate users on login
validate_ip: # boolean indicating whether to pass the user's ip address to the validation script
validate_custom_exit_status: # custom exit status returned by the validation script 
validate_custom_status_message: # message to display to the user if the validation script returns the custom exit status
remote_user_auth: # see "Remote User Authorization" below
logout_redirect: # url to redirect to when a user logs out of MarkUs, 'DEFAULT' will redirect to the login page, 'NONE' will redirect to a 404 page.
repository:
  type: # repository type used to store student submissions. Choose from 'git', 'svn', 'mem'
  git_shell: # (required if type == git) absolute path to the markus-git-shell.sh executable
  url: # (required if type == git or svn) base url used to remotely access a repository over http/https
  ssh_url: # (required if type == git and enable_key_storage == true) base url used to remotely access a repository over ssh
  hooks:
    update: # (only used if type == git) absolute path to a script running server side git hooks (update)
    post-receive: # (only used if type == git) absolute path to a script running server side git hooks (post-receive)
    pre-receive: # (only used if type == git) absolute path to a script running server side git hooks (pre-receive)
  client_hooks: # (only used if type == git) absolute path to a script running client side git hooks
  is_repository_admin: # boolean indicating whether MarkUs manages repositories
  storage: # absolute path to the directory where repositories are stored
  permission_file: # absolute path to the file used to store repository access permissions
max_file_size: # maximum file size (in bytes) allowed to be uploaded through the web interface
student_session_timeout: # duration of a student user's session (in seconds)
ta_session_timeout: # duration of a grader user's session (in seconds)
admin_session_timeout: # duration of an admin user's session (in seconds)
enable_key_storage: # boolean indicating whether to allow ssh public key uploads
key_storage: # absolute path to a directory to store ssh public key uploads
student_csv_upload_order: # column order of student csv upload file (choices are: user_name, last_name, first_name, section_name, id_number, email)
ta_csv_upload_order: # column order of grader csv upload file (choices are: user_name, last_name, first_name, email)
logging:
  enabled: # boolean indicating whether to enable logging
  rotate_by_interval: # boolean whether to rotate logs
  rotate_interval: # (required if rotate_by_interval == true) interval used to rotate logs (choose from: daily, weekly, monthly)
  size_threshold: # (required if rotate_by_interval == false) maximum file size (in bytes) of a single log file
  old_files: # maximum number of log files to keep (older files will be deleted)
  log_file: # relative path (from the MarkUs root) to the log file
  error_file: # relative path (from the MarkUs root) to the error log file
autotest:
  enable: # boolean to indicate whether to enable autotests 
  student_test_buffer_minutes: # maximum number of minutes between student tests (see "Student Tests" below)
  server_host: # host of the markus-autotesting server
  server_username: # user running the markus-autotesting server
  server_command: # command to run on the markus-autotesting server to enqueue tests
  client_dir: # absolute path to a directory to store local autotesting files
  max_batch_size: # maximum number of tests to send to the markus-autotesting server in a single batch
scanned_exams:
  enable: # boolean indicating whether to enable scanned exams
  python: # absolute path to a python executable used to perform optical character recognition on scanned exams
  path: # absolute path to a directory to store scanned exam files
nbconvert: # absolute path to a python executable used to convert jupyter notebook files
i18n:
  available_locales: # list of locale strings (choose from: en, es, pt, fr) (Note that en is the only option that is fully supported)
  default_locale: # locale string to use as default (must be one of the options in available_locales)
validate_user_not_allowed_message: # custom message to display to users who fail validation on login
incorrect_login_message: # custom message to display to users who enter an incorrect username
starter_file:
  storage: # absolute path to a directory to store starter files
```

#### Additional queue names

By default, background jobs will be run using the queue specified by the

```yaml
queue:
  default:
```

setting. If you would like to use different queue names for different background jobs, you can specify additional keys (the background job name written in snake case) under the `queue:` key.

For example, the following conifguration:

```yaml
queue:
  default: default
  autotest_specs_job: specs_queue
  split_pdf_job: some_other_one
```

Will run all background jobs using a queue named "default" except for `AutotestSpectsJob` which will use a queue named "specs_queue" and `SplitPdfJob` which will use a queue named "some_other_one".

#### Remote User Authorization

If the `remote_user_auth:` setting is false, MarkUs will attempt to validate a user by passing their user_name and password (and optionally their IP address) to the provided validation script and parsing the exit status of that script.

If the `remote_user_auth:` setting is true, MarkUs assumes that users have already been authenticated and will use the user name supplied by `request.env['HTTP_X_FORWARDED_USER']` to log in.

Note that in development mode, if the `remote_user_auth:` setting is false and `request.env['HTTP_X_FORWARDED_USER']` is not set then [`authenticate_or_request_with_http_basic`](https://api.rubyonrails.org/classes/ActionController/HttpAuthentication/Basic/ControllerMethods.html#method-i-authenticate_or_request_with_http_basic) will be used to perform authentication (any password is valid in this case).

#### Student Tests

Students are only allowed to run one test at a time. This means that a student must wait until the results from a previous test have returned before they can run another one. If a test result never returns (because of an unexpected error) a student will have to wait `student_test_buffer_minutes` before they can run a new test.

#### Environment variables

All of the settings described above can also be set using environment variables. Environment variables start with `MARKUS__` followed by each nested yaml key separated by `__`. For example, 

```sh
MARKUS__REDIS__URL=redis://localhost:6379/1
```

is equivalent to setting this in a yml file:

```yaml
redis:
  url: 'redis://localhost:6379/1'
```

Any setting set by an environment variable will override a setting set in a yml file. 

One setting option can only be changed by an environment variable. To set the relative url root for your MarkUs instance, you must set the `RAILS_RELATIVE_URL_ROOT` environment variable. For example, if your relative url root is `/csc108` then you can start the rails server as:

```sh
RAILS_RELATIVE_URL_ROOT=/csc108 bundle exec rails server
```
