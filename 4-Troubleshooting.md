#### Running scripts fails with Error: ENOENT, stat 'C:\Users\[Username]\AppData\Roaming\npm'

Windows often fails to create an npm directory when installing node. To fix this go to the path 'C:\Users\[Username]\AppData\Roaming' and create a directory called 'npm'
<br/><br/><br/>
#### Tasks keep failing because node packages won't install

The GhostRunner service installs by default as a local service account. This often doesn't have the permissions to do package installs. Change the GhostRunner service to run as a custom user who has administrator privileges. This can be done by navigating to Control Panel -> Administrative Tools-> Services -> GhostRunner -> Properties -> Log On
<br/><br/><br/>
#### Unable to process tasks after installation

GhostRunner processes tasks in a folder on the server. This might not have been set up correctly during the installation process or security permissions might not have been assigned.


To check, open the config file for the GhostRunner service usually installed to "C:\Program Files\Deckard Designs\GhostRunner\GhostRunner.Server.exe.config". Check that a folder exists on the server for the locations specified in both the "ProcessingLocation" and "PackageCacheLocation" settings.
 
If the folders do exist, make sure that the service has permission to both able to read and write (I'm lazy so I just set security on that folder to Full Control to Everyone).
