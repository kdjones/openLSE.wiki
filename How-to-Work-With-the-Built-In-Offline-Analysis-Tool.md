### Initial Steps
1. Run the Network Model Editor
2. [Import the *.xml LSE model that you are interested in testing.](How-to-Build-the-Initial-Network-Model#recalling-a-saved-network-model)
3. [Capture Measurement Samples with the Measurement Sampler (Or Import Saved Samples)](Working-with-the-Built-In-Measurement-Sampler)

### Analysis Types

The offline analysis tool allows you to run in two modes: _single_ and _batch_. The single run is controlled
from the _Network Model Editor_ GUI whereas the batch analysis is executed by importing a specific type of file 
into the _Network Model Editor_.

### Single Run Offline Analysis

Once a measurement sample has been selected for an offline analysis you can either:

1. Run the complete analysis from start to finish
2. Step through each of the major analysis components one at a time

For the former, you can simply select _Offline Analysis_, _Run Complete Analysis_
or use the keyboard shortcut `Ctrl+G`.

[[images/nme-run-complete-analysis.png]]

To step through the analysis, you would utilize the below functions in the _Network Model Editor_ in the
following sequence:

1. Select the measurement sample for the LSE Run as described above.
2. _Offline Analysis_, _Setup_, _Initialize Model_ `Ctrl+Alt+W`
3. _Offline Analysis_, _Setup_, _Map Measurements to the Model_ `Ctrl+Alt+E`
4. _Offline Analysis_, _Observability_, _Determine Active Current Flows_ `Ctrl+Alt+R`
5. _Offline Analysis_, _Observability_, _Determine Active Current Injections_ `Ctrl+Alt+T`
6. _Offline Analysis_, _Observability_, _Resolve to Observed Buses_ `Ctrl+Alt+Y`
7. _Offline Analysis_, _Observability_, _Resolve to Single Flow Branches_ `Ctrl+Alt+U`
8. _Offline Analysis_, _Computation_, _Compute System State_ `Ctrl+Alt+I`
9. _Offline Analysis_, _Computation_, _Compute Line Flows_ `Ctrl+Alt+O`

### Viewing the Results Reports from the Offline Analysis

The _Network Model Editor_ exposes functionality for generating `*.csv` reports for many different
types of information regarding the model, its measurements, and computed values that shed light on the
operation of the LSE algorithm under the given scenarios. There are many different reports available. They
can all be accessed from _Offline Analysis_, _Inspect_.

[[images/nme-view-results-reports.png]]

### Running the Offline Analysis in Batch Mode

To run the offline analysis tool in batch mode you need to first [prepare a batch file]() that can be imported 
by the _Network Model Editor_. To run a batch analysis after the file has been created simply run the 
_Network Model Editor_ and simply navigate to _Offline Analysis_, Run Batch Analysis From File_ or use the keyboard
shortcut `Ctrl+Shift+G`.

[[images/nme-run-batch-analysis-from-file.png]]

#### Notes

A batch analysis works by automatically running multiple offline analyses as
prescribed by the batch file. Within the batch file, each analysis run requires specification of a *model* and
*measurement sample* as a pair. Therefore, it treats each analysis run as a separate computation and does not 
assume that each sequential measurement sample is part of a larger time-series (which implies different behavior
on the part of the algorithm). 

### Next Steps

asdf