# Before the beginning

It is very important to have the ConfigTool in the same Folder which includes "Master_StartUnity.bat" and "ProjektVerteilen.bat". These Batch Files copies the Project Files to the several Slave-Computers.

Also the Project Main-Folder have to use the same name as the .exe File which is included (e.g. The Foldername is "Test" and includes "Test.exe" and "Test_Data"-Folder).

# Start the Tool

To start the ConfigTool you have to open the .exe-File in the ConfigTool-Folder.

The you will find the general Configuration Overview.

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/configtool/ct1.png)

# Import the Configuration-File in ConfigTool

To import the Configuration-File you have too choose "File" and "Open". Now you can choose the Main-Folder of the Project. The Tool will find the ConfigTool automatically.

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/configtool/ct2.png)

# Understanding the Configuration-File

The configuration defines which computer renders which part of the cave.

The first entry is the master with the following settings: 
* the ip of the master-computer
* the port, which will be used to talk with the slaves
* the starting position of the origin

The origin will be the center of your CAVE (When the tracking-system returns (0,0,0) as position you will see everything from this point). If you want to move around in the game, then you will have to move the origin around.

The next entrys are the slaves, each with the following settings:
* the ip of the slave-computer
* which eye will the camera represent for stereoscopy view (left/right)
* how should the camera be rotated to look in the desired direction
* the screenplane with:
  * the position of the screenplane the camera will look through
  * the rotation of the screenplane (currently not needed/working)
  * the scale of the screenplane

If the eye is configured as left/right, then the camera will be moved slighlty to the left/right.
The rotation depends on the wall that this slave will be rendering.
* For the wall in the front, the rotation has to be (0,0,0) 
* For the wall in the left, the rotation has to be (0,-90,0)
* ...

The screenplane position and scale depends on the origin of your CAVE. For example: <br>
The CAVE is 3 x 3 x 3m and when the tracking sends us (0,0,0) then we are in the middle of the cave, but on the ground. As scale we use then (3,3,3). For the wall in the front, you would have to move it 1.5 meters to the front and 1.5 meters higher to place the screenplane in unity just like the real plane of the CAVE. To achieve that we enter (0, 1.5, 1.5) as position and the asymmetric-frustum-script will do the rest for you. 

Like that you can model more/less screens, or screens of different sizes.

# Save the Configuration

After you open the Project you can see on the left side all computers. If you choose one of them, then you can configure it. 

With "Save Configuration" you will save the Configuration.

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/configtool/ct3.png)

#Deploy/Update/Start the Project

You can also deploy, update or start the project over this tool. You can use the three buttons at the right top corner. 

* Deploy: Delete all old Projects on Slave Machines and deploys the choosen Project
* Update: This option is to update a project. If you still work on this. It saves many times.
* Start: The project will start.

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/configtool/ct4.png)

If you click on one of these buttons, then a new window appears. If you see green Text, it works all fine, if you see red Text you have an error. 

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/configtool/ct5.png)


# Edit Path on Slave Machine

You can edit the Path on the Slave machines in the Config Tool. The MenuItem "Edit" and "Path to Slave" will open an new Input Box.

Important: You have to change also the Network Folder to the new Slave-path in "ProjektVerteilen.bat"