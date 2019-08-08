# Concept
Linux services are used to easily run all the robot's components, and to possibly start one particular module with one command :\
Exemple : ```service inmoov_ros start```

These services are started automatically each time the robot starts

# Services used
* inmoov_ros : start roscore and the robot's ros launcher
* inmoov_nginx : start the nginx server with the robot's configuration
* inmoov_mongodb : start the mongodb server with the robot's configuration
* inmoov_gunicorn : start the gunicorn server with host the admin web server
* inmoov_main : start all these services (automatically run at boot)

