The _openLSE_ and the associated _Network Model Editor_ require some user configuration before they can 
work as desired. However, there are only a few settings which are unique to openLSE and the Network 
Model Editor relative to other GSF implementations. 

### Network Model Editor Configuration
For the _Network Model Editor_, there are two tasks which must be completed before the tool can connect
to _openECA_ to read meta-data and to capture measurement samples: (1) the application config file must be 
edited to point to the openECA server and (2) a mapping (`*.ecamap`) file must be placed in the _Model_ folder
of the installation directory that contains measurement mappings for your system (measurements).

#### Modifying the Config File
The config file for the _Network Model Editor_, `NetworkModelEditor.exe.config` located in the _openLSE_ 
installation directory. 

[[images/nme-exe-config-show.png]]

There is only a single setting, `ConnectionString`, that must be set. 

[[images/nme-exe-config-edit.png]]

The `ConnectionString` defines the IP 
address, port number, and interface of the openECA Server. If the _Network Model Editor_ was installed on 
the same machine as openECA and the openECA is publishing from its default port (6190) then this setting 
does not require modification. This step can be executed at any time during the deployment process.

#### Overwriting the `*.ecamap` File
This step must happen only after the input measurements have been mapped to the network model in the 
[modeling procedure](Modeling-Procedure). First, run the _Network Model Editor_ and load the network model
of interest (Ctrl+O).

[[images/nme-create-ecamap-02.png]]

After the model is loaded, you can create the custom `*.ecamap` file to place in the _Model_ folder. Click on
_Utilities_, _Model Actions_, _Create Custom *.ecamap File_.

[[images/nme-create-ecamap-03.png]]

The file that is created is optimized for the measurement set desired by the network model which is important for
performance when using the real-time service. You may have to modify three of the mappings within the file based on
what stage of the modeling process you have completed. You have have to modify:
* `AllStatusWords`
* `AllDigitals`
* `PerformanceMetrics`

The way to tell if you need to modify is simple. For the first two mappings, the _WHERE_ clause will be null. Normally
this will be populated with all of the GUIDs required for that array. You can temporarily modify this with the following 
FILTER statements:

		ECA StatusWords AllStatusWords {
			Values: { FILTER ActiveMeasurements WHERE SignalType='FLAG' }
		}

		ECA Digitals AllDigitals {
			Values: { FILTER ActiveMeasurements WHERE SignalType='DIGI' }
		}

You will want to make sure to not use these blanket statements when running the real-time service in production. For 
_PerformanceMetrics_, you will see that a modification is needed if the mappings are `Undefined`. You can simply replace
the `Undefined` with any GUID when working with the _Network Model Editor_. These GUIDs are important when working with
the real-time service.

Once created, place the `*.ecamap` file in the _Model_ folder and make sure that it is named `UserDefinedMappings.ecamap`.

### openLSE Configuration
The openLSE also requires several settings to be properly configured before it will function as desired. In 
addition to the traditional GSF system settings, the following settings must be configured by modifying the 
config file for the openLSE service, `openLSEService.exe.config`, located in the openLSE installation directory:
* `InputMapping` - The name of the input mapping used by the openLSE for incoming data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your input mapping will be named `Input`, which is configured by default.
* `OutputMapping` - The name of the mapping used by the openLSE for outgoing data. If you utilize the examples provided when creating the `UserDefinedTypes.ecamap` then your output mapping will be named `Output`, which is configured by default.
* `NetworkModelAbsolutePath` - The full path, including the file name, of the LSE network model XML file.
* `PhaseConfiguration` - Either `PositiveSequence` or `ThreePhase`.
* `OverridePhaseConfiguration` - A boolean flag that specifies whether to use the phase configuration in the model or in the system settings.
* `ConnectionString` - Determines the connection to the openECA server. Should be the same as the _Network Model Editor_ `ConnectionString`.

[[images/openlse-exe-config-edit.png]]
