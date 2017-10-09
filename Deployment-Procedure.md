### High Level Deployment Procedure

1. Install openECA
2. Connect PMU Data streams to openECA
3. Configure openECA for openLSE
  1. Import LSE User Defined Types
  2. Create/Import LSE User Defined Mappings
  3. Generate/Export _UserDefinedMappings.ecamap_ for the Network Model Editor
4. Install openLSE (Service, Console, and Network Model Editor)
5. Configure Network Model Editor
  1. Place Network Model Editor _UserDefinedMappings.ecamap_ in Model directory of app
  2. Modify the _.config_ file
  3. Use the Network Model Editor to capture measurement samples  
6. Build the network model by following the _Modeling Procedure_
7. Validate the network model with measurement samples and the Offline Analysis features of the Network Model Editor
8. Configure openECA for openLSE
  1. Create a measurement model for the openLSE using the Network Model Editor
  2. Generate/Export _UserDefinedMappings.ecamap_ for the openLSE
9. Configure openLSE
  1. Modify the _.config_ file
10. Restart the openLSE service and check the openECA Manager and Console for data.

#### Extra Steps for Grafana

1. Install openHistorian
2. Configure openECA to send data to openHistorian
3. Install Grafana and openHistorian plugins


### Extra Steps for Downstream Systems
1. Create an Output Stream to share results

