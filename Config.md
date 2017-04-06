# 28.03.2017 - 04.04.2017
We modified the powerwall project (we want to creatie a prefab for cameras + config):
* We added new cameras for all 4 walls
* We added and modified the existing .xml-file of the teapot-project
   * A cameraID can be added for a slave-pc
   * Only the camera with this ID will be enabled for this slave-pc

ToDo:
* Replace the static cameras by creating them dynamically
* Create a GUI for creating/editing the config-file
* change the structure of the config-file (adding the IP-addresses of the slaves...)
* adding screenplanes for calculating the frustum
