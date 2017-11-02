The openLSE and its offline modeling tools are designed to work with network model data from the GE-Alstom EMS systems. 
When building the initial LSE network model, the best way to accomplish this is to export a snapshot from the EMS 
system using the `hdbexport` utility. The following instructions assume that you have a person on staff that has 
experience with the GE-Alstom system and the `hdbexport` utility.

First, obtain the `*.pattern` files from [here](https://github.com/kdjones/linear-state-estimator/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern) for the following records:
* [`area`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/area.pattern) (_Area_)
* [`cb`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cb.pattern) (_Circuit Breaker_)
* [`co`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/co.pattern) (_Company_)
* [`dv`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/dv.pattern) (_Division_)
* [`ln`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/ln.pattern) (_Line Segment_)
* [`nd`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/nd.pattern) (_Node_)
* [`cp`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cp.pattern) (_Shunt_)
* [`st`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/st.pattern) (_Substation_)
* [`xf`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/xf.pattern) (_Transformer_)
* [`xfmr`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/area.pattern) (_Transformer Bank_)
* [`tapty`](https://github.com/kdjones/linear-state-estimator/blob/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/area.pattern) (_Transformer Tap_)

Then, work with your EMS Engineering team to obtain an export from habitat. You should end up with a `*.csv` formatted 
text file for each of the above listed records. 

[[images/hdb-export.png]]

#### Next Steps
Once you have exported these files, you need to create a _Model Collection File_ that can be read by the _Network Model 
Editor_. You can find instructions [here](Creating-a-Model-Collection-File).
