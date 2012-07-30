# Creating a new etianen-cms project

The easiest way to get starting with etianen-cms is with a new project. If you want to integrate etianen-cms with an
existing Django project, then you should check out the more advanced [[Adding etianen-cms to your existing project]] guide.


## Installing etianen-cms

etianen-cms and it's dependencies can be installed system-wide as follows:

1. Checkout the latest etianen-cms release and copy or symlink the `src/cms` directory into your `PYTHONPATH`.
2. Checkout the latest [django-optimizations](https://github.com/etianen/django-optimizations) release and copy or symlink the `src/optimizations` directory into your `PYTHONPATH`.
3. Checkout the latest [django-reversion](https://github.com/etianen/django-reversion) release and copy or symlink the `src/reversion` directory into your `PYTHONPATH`.
4. Checkout the latest [django-usertools](https://github.com/etianen/django-usertools) release and copy or symlink the `src/usertools` directory into your `PYTHONPATH`.
5. Checkout the latest [django-historylinks](https://github.com/etianen/django-historylinks) release and copy or symlink the `src/historylinks` directory into your `PYTHONPATH`.
6. Checkout the latest [django-watson](https://github.com/etianen/django-watson) release and copy or symlink the `src/watson` directory into your `PYTHONPATH`.
7. Download the latest [South](http://south.aeracode.org/) release and copy or symlink the `south` directory into your `PYTHONPATH`.

*Note:* Steaps 3-7 of the above are optional, but these additional libraries provide a lot of extra functionality. If you want to
work with a more minimal installation, checkout the more advanced [[Adding etianen-cms to your existing project]] guide.


## Creating a new etianen-cms project

etianen-cms comes with a command-line utility to make setting up a new CMS project easy. You can find it under `src/cms/bin/start_cms_project.py`.
It's a good idea to add the entire `src/cms/bin` directory to your `PATH`, making it quicker to start new cms projects.

Assuming that you've got the `start_cms_project.py` script in your `PATH`, you can create a new project by running the following
command in your terminal.

```
cd ~/path/to/your/workspace
start_cms_project.py your_project_name
cd your_project_name
```

The layout of the new project is similar to the one created by the `django-admin.py startproject`, but comes ready-configured so you
can get started with the CMS with minimal fuss.


## Setting up version control

Using version control is always recommended. The standard CMS project layout creates two Django settings files under `settings/production.py`,
and `settings/local.py`. The `local.py` settings file should be excluded from version control, since it's purpose is to provide
machine-specific settings that override the defaults in `production.py`. If you're using Git, then the following should be added to your
project's .gitignore file.

```
*.pyc
*/settings/local.py
```


## Configuring your project settings

In a text editor, open up `settings/production.py` and `settings/local.py`. These two settings files configure your project,
allowing it to connect to the database, SMTP server and other services it requires to function. You should look over both files
and place all your production settings settings in `production.py`. Any machine-specific overrides used by your development
environment should go in `local.py`. For example, you might want to use a different database username and password locally,
or use a console-based mail backend to avoid spamming during development.

At the very least, you need to ensure that you create an empty database with your chosen database engine and place the corresponding
database settings in your `production.py` settings file.


## Setting up the database

From your project folder, run the following management commands to set up your site in the database.

```
./manage.py syncdb  # Create required database tables.
./manage.py migrate  # Apply database migrations.
./manage.py syncgroups  # Set up default permission groups.
```


## Running your new site

Now you're all set to fire up a development server and get coding. You can run the following command to get started.

```
./manage.py runserver
```


## Create some pages

You can now visit `http://localhost:8000/` in your browser to view your site. At the moment, however, your site has no pages,
so you'll get a 404 error.

If you visit `http://localhost:8000/admin/`, then you'll be able to log in and start adding pages. Try using the sitemap widget
to add a homepage and a few sub-pages to your site, and see how it's reflected on the frontend.



## Getting to know your new project

Now that your site is up and running, it's worth having a look over it's file structure and working out where everything is,
and what it does. There's nothing magic going on - everything works just like a normal Django project. There's a `templates`
directory where you can edit the HTML of your site, and a `static` directory where all static assets live. By editing these
files, you'll be able to style up your site and get some pages online.


## Further reading

Now that you've got a basic CMS site up and running, it's time to go back the [[documentation index|Home]] and read about some of
the CMS features that you can use to enhance your site.

* [[Documentation index|Home]]