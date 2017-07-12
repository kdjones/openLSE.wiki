[openECA](https://github.com/GridProtectionAlliance/openECA) utilizes _user defined types_ to give structure to the streaming time-series input and output of its analytics. User defined types provide the structure needed to create _user defined mappings_, the link between raw measurement metadata and analytic computation. The openLSE comes packaged with a set of pre-defined user defined types that can be used to create user defined mappings. These pre-defined types (data structures) can be found in the openLSE install director `../openLSE/Model/LSEUserDefinedTypes.ecaidl`. This file can be opened in any normal text editor.

To import these user defined types into openECA, you will need to modify a file in the openECA Client App Data directory. The name of the file is `UserDefinedTypes.ecaidl` and it can be found in `..\AppData\Roaming\Grid Protection Alliance\openECAClient`. All that is required is to append (copy-paste) the contents of the `LSEUserDefinedTypes.ecaidl` into the `UserDefinedTypes.ecaidl` and then restart the openECA Client. Afterwards, you should see the following data structures listed in the `Manage Data Structures` tab:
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