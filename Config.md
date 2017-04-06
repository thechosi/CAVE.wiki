# 04.04.2017 - 11.04.2017

* discussed the general structure of the config file with Team Deployment and Testing/Networking
  --> decision: one config file which contains all pc configs instead of a seperate config file for each pc
* modified the config file structure (Assests/StreamingAssests: config_file.xml)
* modified the parsing of the config file (Cave/UnityClusterPackage/Scripts/Node/NodeInformation.cs)
* modified the network connection instantiation and the positioning of the camera 
  (Cave/UnityClusterPackage/Scripts/Node/NodeInformation.cs)
* rotation values rotate camera automatically for each slave/master

Problems:
* Parsing of the config file: difficult and time consuming
* we tried to test our code; coudln't connect our laptops
--> we did not commit our code: other teams might get problems with testing and running their code because our implemented functionality might not work 

ToDo:
* Create a GUI for creating/editing the config-file
* Test if slaves work like they should
* Commit code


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
