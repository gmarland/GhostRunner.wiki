### Overview

A service called GhostRunner should be set up and running after installation. This should always be running as it both schedules and processes tasks.

Generally, after installation, the GhostRunner service will be installed to "C:\Program Files\Deckard Designs\GhostRunner\". All available configuration can be done through GhostRunner.Server.exe.config file located in the root of this folder.

#### Database connection string

Should the location of the database connected to the GhostRunner service need to be changed then this can be done by modifying the DatabaseConnectionString setting in GhostRunner.Server.exe.config.

#### Changing the processing location

GhostRunner needs a place to process the tasks that are being run. This needs to be a place that the service can reach and needs granting sufficient access. By default this will be set to "C:\GR-Processing\" but if this needs changing then modify the ProcessingLocation setting in GhostRunner.Server.exe.config.

Bear in mind that the path sizes in the node package list can grow very large and windows has an upper limit to characters in a directory. Keeping this location close to the root is advised.

#### Changing the cache location

GhostRunner needs a place to store the packages that are cached by tasks that are ran. This needs to be a place that the service can reach and needs granting sufficient access. By default this will be set to "C:\GR-PackageCache\" but if this needs changing then modify the PackageCacheLocation setting in GhostRunner.Server.exe.config.

Bear in mind that the path sizes in the node package list can grow very large and windows has an upper limit to characters in a directory. Keeping this location close to the root is advised.

#### Changing node.js location

GhostRunner runs all its tasks through a node.js environment and so it's important that it's correctly set. After you have installed node.js and GhostRunner make sure that the NodeLocation setting in GhostRunner.Server.exe.config points to the correct location.

#### Changing PhantomJS location

GhostRunner can run PhantomJS scripts but needs to be correctly configured to do so. PhantomJS does not come with an installer and instead can be unzipped to the correct location. It is recommended that PhantomJS is put in "C:\Program Files (x86)\phantomjs" and so the service is configured for that.

If you want to change the location where PhantomJS is installed the change the PhantomJSLocation setting in GhostRunner.Server.exe.config.