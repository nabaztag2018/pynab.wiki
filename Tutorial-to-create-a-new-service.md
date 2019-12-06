
This tutorial is based on the nabairquality service to show you how to create a service that will display visual message on the rabbit as well as play a sound when triggered by a voice command. I'll also show you how to configure the service on the admin page.


# Step 1 : create the django app

`source venv/bin/activate`

`python manage.py startapp YourNewServiced`

# Step 2 : a few magic things to perform

Copy urls.py and the template directory from nabairqualityd (you need to modify the service name inside the directory).

* urls.py is used to map the "settings" page to ....( Paul ?)
* the template directory contains the settings.html file that will implement the interface to modify the configuration data

You also need to put `NABAZTAG_SERVICE_PRIORITY = 7` in __init__.py and finally to add YourNewServiced in the INSTALLED_APPS section of nabweb/settings.py ()

You're now ready to develop your own service.

# New service developpement

## Data

All the persistent data (whether they are configurable by the user or you just use them in your service) needs to be in models.py

## Service

YourNewServiced.py is where all the action takes place. Lets explore this VIP script:

`__init__` : this where the variables get their default values
`get_config` : get_config is called at boot and everytime new data are sent by the HTML interface. (pourquoi on retourne info si la config a changé)

`update_next` : pas bien compris

`compute_next` : this is where you tell the system how often you want to update the displayed information (in the example, every hour)

`perform` : perform is called whenever the system wants you to update the data or if a voice command is triggered.In this example the data are updated and two messages are sent to the main process (nabd), one with a LED animation, the other with a sound to be played. 

`update_airquality` : this is where you update the data (you can use an external library if needed)


process_nabd_packet



