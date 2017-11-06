After you have [retrieved an export from the EMS](Exporting-from-a-GE-Alstom-EMS), 
[created a model collection file](Creating-a-Model-Collection-File) and (somewhat optionally at this point)
[created the extension files for measurement mapping](Create-Extension-Files-for-Mapping-Measurements-to-the-Model)
you are then ready to build the initial LSE network model. For this process, you will of course use the
_Network Model Editor_.

### Importing the Model Collection File
The first step is to import the model collection file. You do this with _File_, _Open_, _Hdb Export List File_. 
Note that TVA should use a specific loader for this task due to an abnormal modeling convention.

[[images/nme-open-model-collection-file.png]]

This will automatically initiate a model build process that can take up to several minutes depending on the size
of the original network model.

#### Save the Original Model Build
It is good practice to save the network model at different stages throughout this process. Now is one of those times.
You can (at any time) save the network model with _File_, _Save_, _Xml Network Model_ or with `Ctrl+S`.

[[images/nme-save-xml-network-model.png]]

#### Recalling a Saved Network Model
You can at any time recall a previously saved network model with _File_, _Open_, _Xml Network Model_ or with
`Ctrl+O`.

[[images/nme-open-xml-network-model.png]]

### Bulk Pruning
Once the import from the model collection file is complete the next step is bulk pruning. The purpose of this step is
to remove any unnecessary sections from the model that, perhaps, don't make sense in the scope of your work. For example,
you may wish to remove all external companies and all voltage levels below 115kV. There are three bulk pruning methods
available in the _Network Model Editor_:

* *Prune by Company* - Removes unwanted companies and any of their child records.
* *Prune by Voltage Level* - Removes all nodes from unwanted voltage levels and any residual connecting equipment. When parent records are left empty they are also removed.
* *Prune by Substation* - Removes all unwanted substations and their child records. When parent records become empty they are also removed.

This process is executed in two stages. First, the context menu of the _Network Model Editor_ is used to select the records to *RETAIN*, 
or keep.

[[images/nme-retain-voltage-level.png]]

This is repeated for each record that is wished to be kept. After all records to be kept have been selected, the second step is executed.
The second step is performed by going to _Utilities_, _Model Actions_, _Prune by XX_ where _XX_ is the record type you are pruning by.

[[images/nme-prune-by-voltage-level.png]]

After bulk pruning, save a copy of the file.

### Modeling Status Words
After completing the bulk pruning, the next step is to create the `StatusWord` records for the network model. With _openECA_, this
process is entirely automated. You will need to have [configured the network model editor](Configur-the-Network-Model-Editor-for-Modeling)
to establish a meta-data connection to openECA. Once this is done, [connect to openECA](Establish-a-MetaData-Connection-to-openECA).

Once a connection has been established you are ready to create the status words. This is done by going to
_Utilities_, _Model Actions_, _Create Measurements_, _Status Flags_ as show below.

[[images/nme-create-status-flags.png]]

Once this is complete, you are ready to use your extension files to map measurements to your model. Save a copy of your model.

### Mapping Measurements with Extension Files
Previously, you [created extension files](Create-Extension-Files-for-Mapping-Measurements-to-the-Model) that contained measurement
mapping information. Now, you can use the model you have created and the _Network Model Editor_ to import these extension files and
map the measurements to the network model. This is accomplished by going to _File_, _Open_, _Extension File_ and then select the
particular extension file of interest.

[[images/nme-open-extension-file.png]]

Repeat this process for each extension file you are using. Save a copy of your model.

### Prune by Observability
Now that you have mapped all of your measurements to the model, the LSE can figure out what the maximum observability is for the network
and remove any substations from the model that contain no observed nodes. However, if a substation has only one observed node it is preserved
in this process. This process is executed with _Utilities_, _Model Actions_, _Prune Model_.

[[images/nme-prune-by-observability.png]]

This concludes the initial model build process. Save a copy of your model.

### Next Steps
You have two options for proceeding. You can either begin the [testing and validation of your model](How-to-Work-With-the-Built-In-Offline-Analysis-Tool) with the measurement sampler
and offline analysis built into the _Network Model Editor_ (recommended) or you can continue the modeling process and 
[create the meta data for the output measurements](How-to-Create-Output-Measurement-MetaData-in-openECA) in openECA.
