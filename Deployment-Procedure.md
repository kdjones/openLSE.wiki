### High Level Deployment Procedure

* [Install openECA](https://github.com/GridProtectionAlliance/openECA)
* [Connect PMU Data streams to openECA](Connecting-PMU-Data-Streams-to-openECA)
* _Configure openECA for openLSE_
  * [Import LSE User Defined Types into openECA](Importing-the-openLSE-User-Defined-Types-into-openECA)
  * Create/Import LSE User Defined Mappings
  * Generate/Export _UserDefinedMappings.ecamap_ for the Network Model Editor
  
* Install openLSE (Service, Console, and Network Model Editor)
* Configure Network Model Editor
  * Place Network Model Editor _UserDefinedMappings.ecamap_ in Model directory of app
  * Modify the _.config_ file
  * Use the Network Model Editor to capture measurement samples  
  
* Build the network model by following the _Modeling Procedure_
* Validate the network model with measurement samples and the Offline Analysis features of the Network Model Editor
* Configure openECA for openLSE
  * Create a measurement model for the openLSE using the Network Model Editor
  * Generate/Export _UserDefinedMappings.ecamap_ for the openLSE
  
* Configure openLSE
  * Modify the _.config_ file
  
* Restart the openLSE service and check the openECA Manager and Console for data.

#### Extra Steps for Grafana

* Install openHistorian
* Configure openECA to send data to openHistorian
* Install Grafana and openHistorian plugins


#### Extra Steps for Downstream Systems

* Create an Output Stream to share results

