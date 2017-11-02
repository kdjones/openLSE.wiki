### Network Model Editor Configuration
Before the _Network Model Editor_ can be used for the complete modeling process, it must be configured to
establish a meta-data connection with the openECA. This is done by modifying the application config file.

#### Modifying the Config File
The config file for the _Network Model Editor_, `NetworkModelEditor.exe.config`, is located in the _openLSE_ 
installation directory. 

[[images/nme-exe-config-show.png]]

There is only a single setting, `ConnectionString`, that must be set. 

[[images/nme-exe-config-edit.png]]

The `ConnectionString` defines the IP 
address, port number, and interface of the openECA Server. If the _Network Model Editor_ was installed on 
the same machine as openECA and the openECA is publishing from its default port (6190) then this setting 
does not require modification. This step can be executed at any time during the deployment process.

### Next Steps
* [Build the Network Model](Modeling-Procedure)
