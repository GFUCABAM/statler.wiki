# Development
* PyCharm Professional (Free with [student license](https://www.jetbrains.com/student/))
* [PostgreSQL](http://www.postgresql.org/download/windows/)

# Libraries and such
* [Python 3.4](https://www.python.org/downloads/release/python-343/) (3.5 is out, but the Postgres driver isn't ready for 3.5)
* [Django](https://www.djangoproject.com/). To install, open a command prompt and run <code>"C:\python34\Scripts\pip" install Django==1.8.5</code>. Replace <code>C:\python34</code> with the actual location where you installed Python 3.4.
* [psycopg2](http://initd.org/psycopg/download/) (Python postgres driver) (install it [here](http://stickpeople.com/projects/python/win-psycopg/); once you download the installer, right click it and select run as administrator)
* [Requests](http://docs.python-requests.org/en/latest/user/install/#install); run command line as administrator and type `pip install requests`

# Tutorial
[This tutorial](https://docs.djangoproject.com/en/1.8/intro/tutorial01/) provides a fantastic, concise overview of how Django works.

# Notes
* All of these have windows installers, which is how I've set up my dev machine.
* A virtual environment is probably the correct way to configure things, but figuring that out could take some work.

# Getting Stuff Up and Running
On Windows

1. set the password to '12345' during installation of PostgreSQL. If you made it something else, change it on step 5
2. Launch Start > All Programs > PostgreSQL 9.4 > pgAdmin III
3. double click 'PostgreSQL 9.4 (localhost:5432)' on the left pane. If that isn't there, see [here](http://www.postgresql.org/docs/current/static/creating-cluster.html).
4. enter password '12345' or whatever you made it during install
5. (if you need to change the password to '12345', go to File > Change Password)
6. right click 'databases' and click 'New Database...'
7. enter name 'statler' and owner 'postgres' and click OK
8. open command prompt
9. <code>cd "&lt;path of your statler working directory&gt;"</code>
10. <code>python manage.py migrate</code> (if it says <code>'python' is not recognized as an internal or external command, operable program or batch file.</code>, add the python installation folder to your [path variable](http://geekswithblogs.net/renso/archive/2009/10/21/how-to-set-the-windows-path-in-windows-7.aspx).)
11. <code>python manage.py createsuperuser</code> and fill out the prompts
12. <code>python manage.py runserver</code>
13. go to localhost:8000/admin/ in a web browser
14. enter the credentials you created for <code>createsuperuser</code>
15. click 'Plays', click 'Add Play' and add a play
16. go to http://localhost:8000/