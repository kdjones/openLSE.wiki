[openECA](https://github.com/GridProtectionAlliance/openECA) utilizes _user defined types_ to give structure to the streaming time-series input and output of its analytics. User defined types provide the structure needed to create _user defined mappings_, the link between raw measurement metadata and analytic computation. The openLSE comes packaged with a set of pre-defined user defined types that can be used to create user defined mappings. These pre-defined types (data structures) can be found in the openLSE install director `../openLSE/Model/LSEUserDefinedTypes.ecaidl`. Alternatively, the file can be downloaded from [here](downloads/LseUserDefinedTypes.ecaidl). This file can be opened in any normal text editor. 

To import these user defined types into openECA, you can use the openECA Client. From the top-level menu, 
navigate to _Data Management_ and _Import Data_.


 [[images/client-import-user-defined-types.png]]
 
Under the UDT file section, click _Browse_ and select the desired file.

 [[images/client-select-udt-file-browse.png]]
 
Once the file is selected, click _Read UDT File_. You should see a list of the data structures that were in the file.

 [[images/client-read-udt-file.png]]
 
Select each of the data structures that you wish to import. Generally, you will want to select all of them. Once the data structures are selected then click the _Import Data_ button at the bottom of the page.
 
Afterwards, you should see the following data structures listed in the `Manage Data Structures` tab:
* `ECA PhasorCollection`
* `ECA VoltagePhasors`
* `ECA CurrentPhasors`
* `ECA Digitals`
* `ECA StatusWords`
* `LSE Input`
* `LSE EstimatorOutput`
* `LSE PerforanceMetrics`
* `LSE NullOutput`

_A screenshot of the `Manage Data Structures` tab_:

 [[images/manage-data-structures.png]]