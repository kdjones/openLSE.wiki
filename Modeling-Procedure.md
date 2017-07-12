[INITIAL SKELETON DRAFT]
### Building the Initial Network Model
1. (For GE-Alstom EMS Users) Use the provided pattern files and the hdbexport utility to [export the first model version](Exporting-from-a-GE-Alstom-EMS.md).
2. [Create](Creating-a-Model-Collection-File.md) an *.xml model collection file 
3. Using the Network Model Editor, import the model collection file to initiate the build sequence.
4. Get a cup of coffee
5. Save the resultant LSE model.
6. Prune the model by company. Save the resultant LSE model.
7. Prune the model by voltage level. Save the resultant LSE model.
8. Establish a MetaData connection to the openECA.
9. Create status word measurements. Save the resultant LSE model.
10. Import each type of input measurement mapping. Save the resultant LSE model.
11. Prune model based on observability. Save the resultant LSE model.
12. Create each type of desired output measurement.
13. Refresh the Metadata to capture the new output measurement GUIDS. Save the resultant LSE model.
14. Run the LSE in offline mode from the network model editor to troubleshoot.

### Running the LSE in Offline Mode
1. Run the Network Model Editor. It contains an offline version of the LSE.
2. Import the *.xml LSE model that you are interested in testing.
3. Start the built-in Measurement Sampler.
4. Capture 1 or more measurement frames with the Measurement Sampler.
5. Select one of the captured frames for the estimation process.
6. Step through the offline process, checking the available reports as you progress.

### Creating Measurement Mapping Files
[Need examples]