#### Database connection error after installation

GhostRunner creates a user in SQL Server when it installs to connect and run as. Sometimes SQL Server authentication is only configured to accept Window Authentication. This should be changed to allow SQL Server and Windows Authentication.

To do this open management studio and on the server select "Properties -> Security -> SQL Server and Windows Authentication".

![](http://i57.tinypic.com/v8ld2q.png)



#### Unable to process tasks after installation

GhostRunner processes tasks in a folder on the server. This might not have been set up correctly during the installation process or security permissions might not have been assigned to the folder.

To check, open the web.config for the GhostRunner service usually installed at "C:\Program Files\Deckard Designs\GhostRunner\web.config". Check that a folder exists on the server in the location specified in the "ProcessingLocation". If the folder does exist make sure that the service is both able to read and write to it (I'm lazy so I just give full control to everyone).
