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
2. _Offline Analysis_, _Setup_, _Initialize Model_
3. _Offline Analysis_, _Setup_, _Map Measurements to the Model_

### Viewing the Results Reports from the Offline Analysis

The _Network Model Editor_ exposes functionality for generating `*.csv` reports for many different
types of information regarding the model, its measurements, and computed values that shed light on the
operation of the LSE algorithm under the given scenarios. There are many different reports available. They
can all be accessed from _Offline Analysis_, _Inspect_.

[[images/nme-view-results-reports.png]]