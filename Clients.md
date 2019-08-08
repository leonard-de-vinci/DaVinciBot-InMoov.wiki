# Concept
You can find the clients in ```/addons/client/*```.\
Clients are tools which can interact with the robots.\
The command line based client works and can drive the robot.\
The graphical interface for the command line utility is not finished, but it mostly consists of graphical code on top of the command line utility.


# How to use the command line utility (websocket_client.py)
_You need a valid API token to interact with the robot (see ```https://github.com/leonard-de-vinci/DaVinciBot-InMoov/wiki/Web-Admin-Interface```_
1- Get the current robot position and store it in a file : ```./websocket_client.py <InMoov IP> info -f <out_file> -x <API token> -p 8765```
2- Edit the current position file to generate the position you want.
3- Send the new position to the robot : ```./websocket_client.py <InMoov IP> move -f <out_file> -x <API token> -p 8765```