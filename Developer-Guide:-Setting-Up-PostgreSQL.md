1. Install the necessary PostgreSQL packages:

   ```console
   #> apt-get install postgresql postgresql-client postgresql-contrib libpq-dev
   ```

2. Make sure that you have set an UTF-8 locale/encoding (e.g. set `LANG=en_CA.UTF-8` environment variable). The postgresql cluster will be created in the encoding which is currently set. Type `locale` in the terminal and you should see something similar to the following:

    ```console
    $> locale
    LANG=en_CA.UTF-8
    LC_CTYPE="en_CA.UTF-8"
    LC_NUMERIC="en_CA.UTF-8"
    LC_TIME="en_CA.UTF-8"
    LC_COLLATE="en_CA.UTF-8"
    LC_MONETARY="en_CA.UTF-8"
    LC_MESSAGES="en_CA.UTF-8"
    LC_PAPER="en_CA.UTF-8"
    LC_NAME="en_CA.UTF-8"
    LC_ADDRESS="en_CA.UTF-8"
    LC_TELEPHONE="en_CA.UTF-8"
    LC_MEASUREMENT="en_CA.UTF-8"
    LC_IDENTIFICATION="en_CA.UTF-8"
    LC_ALL=
    ```

3. For simplicity we create a database user "markus" with the same password, to which superuser privileges will be granted. We will use this user for MarkUs later. As root execute the following (be careful not to forget any backslashes or single-/double-quotes):

    ```console
    #> sudo -u postgres psql postgres
    postgres=# \password postgres
    postgres=# create role markus createdb login password 'markus';
    postgres=# \q
    CREATE ROLE
    ```

    If you keep getting the following when you try to enter your password:

    ```console
    #> su -c "psql -c \"create user markus with superuser password
    'markus';\""
    postgres Password:
    su: Authentication failure
    ```
    You can run the following instead:

    ```console
    #>sudo su
    Password:
    #> su -c "psql -c \"create user markus with superuser password
    'markus';\"" postgres
    CREATE ROLE
    ```

4.  Finally, we need to change a line in the configuration file of the PostgreSQL database. As root open `pg_hba.conf` (sometimes `pg_hdb.conf`) in `/etc/postgres/\<pg-version\>/main/` or in `/etc/postgresql/\<pg-version\>/main/` and look for the following lines (the first one is actually only a comment):

    ```
    # "local" is for Unix domain socket connections only
    local   all         all                               peer
    ```
    Now change the second line like so:

    ```
    local   all         all                               md5
    ```

5.  Restart PostgresSQL in order to apply those configuration changes to the server:

    ```console
    #> /etc/init.d/postgresql restart
    ```

6.  To test if everything went fine we try to connect to the "postgres" database using our newly created user:

    ```console
    #> psql postgres markus
    ```
    You will be asked for a password, so type "markus". After that you should see the console of PostgreSQL.
