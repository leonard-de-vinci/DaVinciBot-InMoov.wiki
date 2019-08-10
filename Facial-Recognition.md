# Concept
InMoov robot can recognize faces.\
This part of the project has already been developed 2 years ago, so we mostly need to reuse this work and integrate it with the current project.\

# Demo
As a demo, you can use the follow_face.py script (located in ```/inmoov_catkin_ws/src/inmoov/scripts```), which is based on the previously mentionned work and OpenCV.\
You will need to install and compile OpenCV on the NVidia Jetson before using it.\
This script mark each face it founds with a red square (and the person's name if this person is already known in the faces database), and will try to follow the person by moving the robot's head.