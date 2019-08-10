# Concept
ROS is at the heart of InMoov's logic.\
All movements of the robot are controlled through ROS topics : there's one topic for each microcontroller (and one microcontroller for each articulation).\
ROS is the link between all parts of the robot : web server, audio/video streaming server, websocket server (for remote control), internal databases, logs and config files.\
It ensures compatibility and communication between all these parts.\
You can find all the ROS workspace in ```/src/inmoov```.\
The InMoov package is located at ```/src/inmoov/src/inmoov```.

Contents :
- ```launch``` : ROS launchers
- ```script``` : all python scripts (see more details below)
- ```faces``` : picture of InMoov's known faces
- ```control``` : JSON control file samples
- ```config``` : config files (min/max angles)
- ```action``` : ROS actions (used for robot movement)
- ```srv``` : messages used by the action server

_For ```script``` folder_ \
Main scripts are : 
- follow_face.py (demo script which follow faces in robot's field of view)
- websocket_serveur.py (remote control API server, so it must be run to use the remote control API)
- inmoov_controller_client.py (provides a Python object to easily control the movement, used by the remote control API)
- inmoov_controller_server.py (ROS action server which handles move request and split it in different submessages foreach topics of the robot)\
The other folders contains additional utilities like database management, JSON processing ... which are used by main scripts.


# Schéma
![](https://raw.githubusercontent.com/leonard-de-vinci/DaVinciBot-InMoov/master/InMoov_Structure.png)

