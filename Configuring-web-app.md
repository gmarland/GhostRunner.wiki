## Overview

Generally, after installation, the GhostRunner web app will be installed to  "C:\inetpub\wwwroot\GhostRunner\". All available configuration can be done through web.config file located in the root of this folder.

### Database connection string

Should the location of the database connected to the GhostRunner web app need to be changed then the can be done by modifying the following in web.config

<setting name="DatabaseConnectionString" serializeAs="String">
   <value>Data Source=(local)\SQLEXPRESS;Initial Catalog=GhostRunner;Persist Security Info=True;User ID=sa;Password=ServerPassword</value>
</setting>