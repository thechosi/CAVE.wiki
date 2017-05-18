# How To Use

The deployment scripts can be used manually by running them with the correct parameters (help shows up if you don't give parameters) or by simply using our GUI that does the work for you. Just enter your CAVE configuration and project and hit deploy/start.

# Which Applications

* Visual Basic GUI
* Batch Scripts
* Perl Scripts

# How it works

Since the possibilities in our CAVE (made by IMSYS) are very limited we had to rely on a relatively complicated method for the deployment to the CAVE-Clients: 

* Deploy: 
1. Enter parameters
2. Add command to IMSYS' JVM config file (on client)
3. Restart JVM (on client)
4. Copy files to destination folder (xcopy)

* Start
1. give parameter (project name) to batch script
2. batch script uses perl sockets to speak to JVM on clients which execute the command specified in <Deploy>

Because of these limitations porting the deployment scripts to a different CAVE setup likely requires modification.