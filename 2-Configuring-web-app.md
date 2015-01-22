### Overview

Generally, after installation, the GhostRunner web app will be installed to  "C:\inetpub\wwwroot\GhostRunner\". All available configuration can be done through web.config file located in the root of this folder.

#### Database connection string

Should the location of the database connected to the GhostRunner web app need to be changed then the can be done by modifying the DatabaseConnectionString setting in the web.config.

It uses an SQLite database so changing the path will create a new database.

#### Disabling account creation

After all the required users have been entered into GhostRunner the "CREATE AN ACCOUNT" button can be disabled. This will stop new users from being created and stop any unwanted access to your scripts.

Disabling the create users button can be done by changing the AllowAccountCreate setting of the web.config to false.
