# Database Setup
## Local PostgreSQL Setup
Ensure that Postgres Server is running.
I'm using the Postgres Mac App, from postgresapp.com. On Windows, check the System Services.  

NOTE: On Windows, you cannot set the `postgres` user to have a blank password, so for this project I used the password `postgres`. On Mac, you can have a blank password for the `postgres` user.  

Open a Terminal/CMD Window where the Postgre utils are added to the $PATH and execute the following to create the database:

    createdb -h localhost -p 5432 -U postgres pokemonteams

This will set the Database User to `postgres` and leave the Password blank.

To verify the database, use the following commands to connect to the database:

    psql pokemonteams postgres

Use `\dt` to view the Database Tables (after the intial run). And query with the following:

    select * from pokemon;

The `spring.jpa.hibernate.ddl-auto=create` property (in `resources/application.properties`) can be changed to `create-drop` to delete the database after running. Or `update`. This can be useful in development.


## Database_URL
This app uses the `DATABASE_URL` to connect to the database. This is a requirement for it to be deployed to Heroku.  
To run this app locally, the `DatabaseConfiguration.java` class uses a default `DATABASE_URL` of

    postgres://postgres:@localhost:5432/pokemonteams

You can also use the Environmental Variables in your IDE, or set them in the CLI if using that way to Build, Test and Run.
* Mac: Locally on the CLI: Run `source setEnvironmentVariables.sh`
* Windows: Locally on the CLI: Run `setEnvironmentVariables.bat`, this will set the URL to include the `postgres` password.
* In the IDE: Set the Run Configurations Environmental Variables.

***

# PhantomJS
## Local Setup
This app uses PhantonJS Driver as part of the screen scraping. When the pages are loaded, they contain JavaScript which loads the HTML. PhantomJS will render the pages in HTML.

To install it locally, use the following:  
I'm on a Mac, and it won't let me install `phantomjs` to `/usr/bin`, so I have a Tools folder that I use for these development tools. I used the `~/.bash_profile` file to add it to the `$PATH`.

1. Download [PhantomJS](http://phantomjs.org/download.html) and unzip it into a directory.
1. Add the location of `phantomjs` to the `$PATH` via the `~/.bash_profile`.  
   `vim ~/.bash_profile` and add `export PATH=$PATH:~/Tools/phantomjs-2.1.1-macosx/bin`.  
   `source ~/.bash_profile` to add it to the path.
1. Test if it is added to your CLI by executing `phantomjs`, to exit `Ctrl+C`.

## Heroku BuildPack
To add the Heroku BuildPack for PhantomJS, use the following:

    $ heroku buildpacks:add https://github.com/stomita/heroku-buildpack-phantomjs
    $ git push heroku master