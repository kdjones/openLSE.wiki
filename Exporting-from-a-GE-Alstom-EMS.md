The openLSE and its offline modeling tools are designed to work with network model data from the GE-Alstom EMS systems. When building the first LSE network model, the best way to accomplish this is to export a snapshot from the EMS system using the `hdbexport` utility. The following instructions assume that you have on staff a person that has experience with the GE-Alstom system and the `hdbexport` utility.
First, obtain the `*.pattern` files from [here](https://github.com/kdjones/linear-state-estimator/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern) for the following records:
* `area` (_Area_)
* `cb` (_Circuit Breaker_)
* `co` (_Company_)
* `dv` (_Division_)
* `ln` (_Line Segment_)
* `nd` (_Node_)
* `cp` (_Shunt_)
* `st` (_Substation_)
* `xf` (_Transformer_)
* `xfmr` (_Transformer Bank_)
* `tapty` (_Transformer Tap_)

Then, work with your EMS Engineering team to obtain an export from habitat. You should end up with a `*.csv` formatted text file for each of the above listed records. 