The openLSE and the associated Network Model Editor require some user configuration before they can work as desired. 
However, there are only a few settings which are unique to openLSE and the Network Model Editor relative to other GSF implementations. 

### Network Model Editor Configuration
For the Network Model Editor, there is only a single setting, `ConnectionString`, that must be defined. 
You can define this by modifying the config file for the Network Model Editor, `NetworkModelEditor.exe.config`, 
located in the openLSE installation directory. The `ConnectionString` defines the IP address, port number, and 
interface of the openECA Server.

### openLSE Configuration
The openLSE also requires several settings to be properly configured before it will function as desired. In 
addition to the traditional GSF system settings, the following settings must be configured by modifying the 
config file for the openLSE service, `openLSEService.exe.config`, located in the openLSE installation directory:
* `InputMapping` - The name of the input mapping used by the openLSE for incoming data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your input mapping will be named `Input`, which is configured by default.
* `OutputMapping` - The name of the mapping used by the openLSE for outgoing data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your output mapping will be named `Output`, which is configured by default.
* `NetworkModelAbsolutePath` - The full path, including the file name, of the LSE network model XML file.
* `PhaseConfiguration` - Either `PositiveSequence` or `ThreePhase`.
* `OverridePhaseConfiguration` - A boolean flag that specifies whether to use the phase configuration in the model or in the system settings.
