The openLSE requires several settings to be properly configured before it will function as desired. In 
addition to the traditional GSF system settings, the following settings must be configured by modifying the 
config file for the openLSE service, `openLSEService.exe.config`, located in the openLSE installation directory:
* `InputMapping` - The name of the input mapping used by the openLSE for incoming data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your input mapping will be named `Input`, which is configured by default.
* `OutputMapping` - The name of the mapping used by the openLSE for outgoing data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your output mapping will be named `Output`, which is configured by default.
* `NetworkModelAbsolutePath` - The full path, including the file name, of the LSE network model XML file.
* `PhaseConfiguration` - Either `PositiveSequence` or `ThreePhase`.
* `OverridePhaseConfiguration` - A boolean flag that specifies whether to use the phase configuration in the model or in the system settings.
* `ConnectionString` - Determines the connection to the openECA server. Should be the same as the _Network Model Editor_ `ConnectionString`.
* `FramesPerSecond` - The frequency that the algorithm will be executed. For large systems, set this to `1`.
* `LagTime` - How long to wait for measurements before calculation. Depends on the performance of your system.
* `LeadTime` - How "early" to accept measurements. Depends on the performance of your system.

[[images/openlse-exe-config-edit.png]]
