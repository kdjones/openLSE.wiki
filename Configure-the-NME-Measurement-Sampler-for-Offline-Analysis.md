For the _Network Model Editor_ to be able to use the built-in measurement sampler function for offline-analysis it
must first have a valid `*.ecamap` file placed in the _Model_ folder of the installation directory. This file should 
contain the measurement mappings for the system. The _Network Model Editor_ has a function to automatically create this
file for you.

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

