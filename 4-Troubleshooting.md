#### Database connection error after installation

GhostRunner creates a user in SQL Server when it installs to connect and run as. Sometimes SQL Server authentication is only configured to accept Window Authentication. This should be changed to allow SQL Server and Windows Authentication.

To do this open management studio and on the server select "Properties -> Security -> SQL Server and Windows Authentication".

![](http://i57.tinypic.com/v8ld2q.png)

