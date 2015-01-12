### Overview

A service called GhostRunner will be running after installation. This should always be running and both schedules tasks as well as processes them.

Generally, after installation, the GhostRunner service will be installed to "C:\Program Files\Deckard Designs\GhostRunner\". All available configuration can be done through GhostRunner.Server.exe.config file located in the root of this folder.

#### Changing node.js location

GhostRunner runs all its tasks through a node.js environment and so it's important that this is correctly set. After you have installed node.js and GhostRunner make sure that the setting NodeLocation in GhostRunner.Server.exe.config points to the correct location.