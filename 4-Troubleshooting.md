#### Database connection error after installation

GhostRunner creates a user in SQL Server when it installs which it then use to connect as. Sometimes SQL Server authentication is only configured to accept Window Authentication. This should be changed to allow SQL Server and Windows Authentication.

To do this open management studio and on the server select "Properties -> Security -> SQL Server and Windows Authentication" and hit OK.

![](http://i57.tinypic.com/v8ld2q.png)

SQL Server will then need to be restarted for the changes to take effect.


#### Unable to process tasks after installation

GhostRunner processes tasks in a folder on the server. This might not have been set up correctly during the installation process or security permissions might not have been assigned.

To check, open the web.config for the GhostRunner service usually installed to "C:\Program Files\Deckard Designs\GhostRunner\web.config". Check that a folder exists on the server at the location specified in the "ProcessingLocation" setting. If the folder does exist, make sure that the service has permission to both able to read and write (I'm lazy so I just set security on that folder to Full Control to Everyone).
