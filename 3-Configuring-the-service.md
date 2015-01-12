### Overview

A service called GhostRunner should be set up and running after installation. This should always be running and both schedules tasks as well as processes them.

Generally, after installation, the GhostRunner service will be installed to "C:\Program Files\Deckard Designs\GhostRunner\". All available configuration can be done through GhostRunner.Server.exe.config file located in the root of this folder.

#### Changing the processing location

GhostRunner needs a place to process the tasks that are being run. This needs to be a place which the service can reach and needs to be set the correct user privileges. By default this will be set to "C:\Program Files\Deckard Designs\GhostRunner\Processing\" but should you wish to alter that the change "ProcessingLocation" in GhostRunner.Server.exe.config.

#### Database connection string

Should the location of the database connected to the GhostRunner service need to be changed then the can be done by modifying the DatabaseConnectionString setting in GhostRunner.Server.exe.config.

#### Changing node.js location

GhostRunner runs all its tasks through a node.js environment and so it's important that this is correctly set. After you have installed node.js and GhostRunner make sure that the setting NodeLocation in GhostRunner.Server.exe.config points to the correct location.

#### Changing PhantomJS location

GhostRunner can run PhantomJS scripts but needs to be correctly configured to do so. PhantomJS does not come with an installer and instead can be unzipped to the correct location. It is recommended that PhantomJS is put in "C:\Program Files (x86)\phantomjs" and so the service is configured for that.

If you want to change the location where PhantomJS is installed the change the PhantomJSLocation setting in GhostRunner.Server.exe.config.