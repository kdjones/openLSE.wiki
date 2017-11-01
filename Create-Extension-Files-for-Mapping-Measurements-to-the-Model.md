### The Importance of Measurement Mapping
You'll hear the term _measurement mapping_ used generically in many instances throughout this Wiki. Each of them
may refer to a different type of mapping that must take place. From the perspective of input there are two types of
mapping. First, you have to [define a mapping](Configure-the-NME-Measurement-Sampler-for-Offline-Analysis) that tells
openECA which measurements to send to the _openLSE_. This mapping is part of the [deployment procedure](Deployment-Procedure).
The second type of mapping is the one that tells the network model which measurements monitor which equipment. This is
done as part of the [modeling procedure](Modeling-Procedure) and is persisted as part of the network model file.

### The Use of Extension Files
The _Network Model Editor_ utilizes additional files that follow a similar format to that of the GE-Alstom hdbexport
output in order to semi-automate the network model measurement mapping. There are five files which are available for
mapping measurements to the model:

* [`cb_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cb_extension.pattern) - An extended schema of the `CB` record that allows to map the digital signals from the PMU stream to a `CircuitBreaker` in the network model.
* [`cp_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cp_extension.pattern) - An extended schema of the `CP` record that allows to map current injection phasors to `Shunt` devices in the network model.
* [`ln_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/ln_extension.pattern) - An extended schema of the `LN` record that allows to map current flow phasors to the `LineSegment` elements in the network model.
* [`nd_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/nd_extension.pattern) - An extended schema of the `ND` record that allows to map voltage phasors to `Node` records in the network model.
* [`xf_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/xf_extension.pattern) - An extended schema of the `XF` record that allows to map current flow phasors to the `Transformer` records in the network model.

The files are `*.csv` format files where the column headers are defined like the `*.pattern` files in the above links.
The following descriptions explain the meaning of each field in the extension files.

#### `cb_extension`
* `#record cb` - Always `CB`.
* `%SUBSCRIPT` - The integer index of the associated `CB` record as it exists in the hdbexport.
* `id_cb` - The string identifier of the associated `CB` record as it exists in the hdbexport.
* `id_st` - The string identifier of the parent substation of the associated `CB` record as it exists in the hdbexport.
* `open_device` - The `DeviceAcronym` of the PMU that measures the digital signal containing the breaker status.
* `open_historian_id` - The GUID of the digital measurement that contains the breaker status.
* `open_bit_position` - The bit position, as a string, as defined [here](https://github.com/kdjones/lse/blob/master/Source/Libraries/SynchrophasorAnalytics/Measurements/BreakerStatusBit.cs)

#### `cp_extension`
* `#record cp` - Always `CP`.
* `%SUBSCRIPT` - The integer index of the associated `CP` record as it exists in the hdbexport.
* `id_cp` - The string identifier of the associated `CP` record as it exists in the hdbexport.
* `id_st` - The string identifier of the parent substation of the associated `CP` record as it exists in the hdbexport.
* `nd_device` - The `DeviceAcronym` of the PMU that measurements the current phasor of the shunt.
* `nd_historian_id_magnitude` - The GUID of the current phasor magnitude measurement.
* `nd_historian_id_angle` - The GUID of the current phasor angle measurement.

#### `ln_extension`
* `#record ln` - Always `LN`.
* `%SUBSCRIPT` - The integer index of the associated `LN` record as it exists in the hdbexport.
* `id_ln` - The string identifer of the associated `LN` record as it exists in the hdbexport.
* `id_line` - The string identifier of the parent transmission line of the associated `LN` record as it exists in the hdbexport.
* `id_dv` - The string identifier of the parent division of the associated `LN` record as it exists in the hdbexport.
* `nd_device` - The `DeviceAcronym` of the PMU that measures the _FROM_ side of the line segment. `Undefined` if none.
* `nd_historian_id_magnitude` - The GUID of the current flow phasor magnitude measurement of the _FROM_ side. `Undefined` if none.
* `nd_historian_id_angle` - The Guid of the current flow phasor angle measurement of the _FROM_ side. `Undefined` if none.
* `znd_device` - The `DeviceAcronym` of theh PMU that measures the _TO_ side of the line segment. `Undefined` if none.
* `znd_historian_id_magnitude` - The GUID of the current flow phasor magnitude measurement of the _TO_ side. `Undefined` if none.
* `znd_historian_id_angle` - The Guid of the current flow phasor angle measurement of the _TO_ side. `Undefined` if none.

#### `nd_extension`
* `#record nd` - Always `ND`.
* `%SUBSCRIPT` - The integer index of the associated `ND` record as it exists in the hdbexport.
* `id_st` - The string identifier of the parent substation of the associated `ND` record as it exists in the hdbexport.
* `id_nd` - The string identifier of the `ND` record as it exists in the hdbexport.
* `nd_device` - The `DeviceAcronym` of the PMU that measures the voltage phasor of the node.
* `nd_historian_id_magnitude` - The GUID of the voltage phasor magnitude measurement.
* `nd_historian_id_angle` - The GUID of the voltage phasor angle measurement.

#### `xf_extension` 
* `#record xf` - Always `XF`.
* `%SUBSCRIPT` - The integer index of the associated `XF` record as it exists in the hdbexport.
* `id_xf` - The string identifier of the associated `XF` record as it exists in the hdbexport.
* `id_xfmr` - The string identifier of the parent transformer bank of the associated `XF` record as it exists in the hdbexport.
* `id_st` - The string identifier of the parent substation of the associated `XF` record as it exists in the hdbexport.
* `nd_device` - The `DeviceAcronym` of the PMU that measures the _FROM_ side of the line segment. `Undefined` if none.
* `nd_historian_id_magnitude` - The GUID of the current flow phasor magnitude measurement of the _FROM_ side. `Undefined` if none.
* `nd_historian_id_angle`- The Guid of the current flow phasor angle measurement of the _FROM_ side. `Undefined` if none
* `znd_device` - The `DeviceAcronym` of theh PMU that measures the _TO_ side of the transformer. `Undefined` if none.
* `znd_historian_id_magnitude` - The GUID of the current flow phasor magnitude measurement of the _TO_ side. `Undefined` if none.
* `znd_historian_id_angle` - The Guid of the current flow phasor angle measurement of the _TO_ side. `Undefined` if none.
* `tap_device` - The `DeviceAcronym` of the PMU device that measures the curren tap setting.
* `tap_historian_id` - The GUID of the tap setting measurement.

##### Notes
* You can create one or all of the extension files for mapping to the network model. Due to observability requirements, you must at least create and import either the node or shunt extension files. 
* You are not required to have each original record present in the extension files - only those which have at least one associated measurement.

### Next Steps
After you have created the extension files you can set them aside until later in the [modeling procedure](Modeling-Procedure) when 
you [import the mappings into the network model](Importing-Extension-Files-into-the-Network-Model). For now, the next step is to
[build the initial network model](How-to-Build-the-Initial-Network-Model).




