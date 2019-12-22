# Downloading and Installing

If you want to get started on working on MarkUs quickly and painlessly, this is the way to do it.

1. Install [Docker](https://docs.docker.com/get-docker/).
2. Clone the Markus repository from GitHub by following the instructions in [Setting up Git and MarkUs](GitHowTo). (This is a document you will want to read very carefully and may come back to.)
3. `cd` into the repository.
4. Run `docker-compose build`.
5. Run `docker-compose run --service-ports --rm rails`. The first time you run this it will take a long time because it'll install all of MarkUs' dependencies, and then seed the MarkUs application with sample data before actually running the server. When the server actually starts, you'll see some terminal output that looks like:

    ```
    Puma starting in cluster mode...
    * Version 4.3.1 (ruby 2.5.3-p105), codename: Mysterious Traveller
    * Min threads: 0, max threads: 16
    * Environment: development
    * Process workers: 3
    * Preloading application
    * Listening on tcp://0.0.0.0:3000
    Use Ctrl-C to stop
    - Worker 0 (pid: 185) booted, phase: 0
    - Worker 1 (pid: 193) booted, phase: 0
    - Worker 2 (pid: 201) booted, phase: 0
    ```
6. After you see this, open your web browser and visit `localhost:3000/csc108`. The initial page load might be slow, but eventually you should see a login page. Use the username `a` and any non-empty password to login.

Hooray! You have MarkUs up and running. Now keep reading for our recommended developer setup.

# Installing and Configuring RubyMine

We strongly recommend RubyMine (a JetBrains IDE) for all MarkUs development. 

1. First, install RubyMine from [here](https://www.jetbrains.com/ruby/download). Note that if you are a current university student, you can obtain a [free license](https://www.jetbrains.com/student/) for all JetBrains software.

2. Complete the setup steps under [Docker: Enable Docker Support JetBrains guide](https://www.jetbrains.com/help/ruby/docker.html#enable_docker).

3. To configure RubyMine to connect to the PostgreSQL database that MarkUs uses for development, first make sure the MarkUs server is running (by doing a `docker-compose run...` as above). Then follow [these instructions](https://www.jetbrains.com/help/idea/running-a-dbms-image.html#429c6f5b) in RubyMine, with the following configuration settings:

    - hostname: `localhost`
    - port: `35432`
    - user: `postgres`
    - password: empty
    - database: `markus_development`

4. (Not sure if this works) Try configuring RubyMine to use a remote ruby interpreter from the docker image: [JetBrains guide](https://www.jetbrains.com/help/ruby/using-docker-compose-as-a-remote-interpreter.html#set_compose_remote_interpreter). Use `app` as the service.
