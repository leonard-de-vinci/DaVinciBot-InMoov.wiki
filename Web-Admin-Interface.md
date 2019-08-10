# Concept
You can find this interface at https://<inmoov_ip>:443.\
This interface can be used to : 
* monitor the ROS topics
* add token and users for the remote control API
* shutdown/reboot the robot
* enable/disable SSH access\


Code is located at ```internal_modules/admin_web_ui```.

> Default user/password : inmoov_admin/inmoov_admin


# Technologies and libraries used
* flask (http stack)
* flask_socketio (websocket stack)
* rospy/roslib (ROS interaction)
* pymongo (MongoDB interaction)
* Gunicorn (Python WSGI HTTP Server)
* Nginx (Reverse proxy + SSL/HTTPS stack)

# Contents
- InMoov_WebServer.py runs the admin web server
- ```config``` folder contains config details (database port and host ...)
- ```static``` folder contains static files used by the web app (Javascript files, pictures ...)
- ```templates``` folder contains the webapp templates (Flask template engine)

