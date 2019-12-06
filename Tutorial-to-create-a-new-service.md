
This tutorial is based on the nabairquality service to show you how to create a service that will display visual message on the rabbit as well as play a sound when triggered by a voice command. I'll also show you how to configure the service on the admin page.


# Step 1 : create the django app

`source venv/bin/activate`

`python manage.py startapp YourNewServiced`

# Step 2 : a few magic things to perform

Copy urls.py and the template directory from nabairqualityd (you need to modify the service name inside the directory).

* urls.py is used to map the "settings" page to ....( Paul ?)
* the template directory contains the settings.html file that will implement the interface to modify the configuration data

You also need to put `NABAZTAG_SERVICE_PRIORITY = 7` in __init__.py and finally to add YourNewServiced in the INSTALLED_APPS section of nabweb/settings.py ()

