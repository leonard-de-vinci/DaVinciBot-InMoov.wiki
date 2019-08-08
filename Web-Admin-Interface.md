# Concept
You can find this interface at https://<inmoov_ip>:443.\
This interface can be used to : 
* monitor the ROS topics
* add token and users for the remote control API
* shutdown/reboot the robot
* enable/disable SSH access

> Default user/password : inmoov_admin/inmoov_admin


# Technologies and libraries used
* flask (http stack)
* flask_socketio (websocket stack)
* rospy/roslib (ROS interaction)
* pymongo (MongoDB interaction)
* Gunicorn (Python WSGI HTTP Server)
* Nginx (Reverse proxy + SSL/HTTPS stack)

