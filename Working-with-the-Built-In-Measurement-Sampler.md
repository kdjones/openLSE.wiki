The `Network Model Editor` is designed to work with measurement samples: frames of 
synchrophasor data that have been serialized for offline analysis. Ideally, a user
will open a network model of interest (one that already contains the appropriate
measurement mappings) and then import a measurement sample to serve as the
_input_ for the test.

There are two mechanisms that can be used to import measurement samples:

1. By opening an XML _measurement sample file_ that had previously been saved.
2. By directly capturing a frame of measurements from openECA.

### Taking Measurement Samples from openECA

The first step to capture live measurements from _openECA_  is to establish a connection
to the _openECA_. You can do this from the menu bar with _openECA_, _Connect_ or with the
keyboard shortcut `Ctrl+Shift+C`.

[[images/nme-openeca-connect.png]]

You should see a success message in the bottom status bar letting you know that the tool
`Received Metadata...`. Once the connection has been established, the next step is to start
the measurement sampler. Similarly from the drop-down menu: _openECA_, _Measurement Sampler_, 
_Start_ or the shortcut `Ctrl+Shift+M`.

[[images/nme-start-measurement-sample.png]]

If the measurement sampler is working, you should get a periodic update to the status bar with
an increasing count of processed measurements. Once this happens, you can take frame samples with
_openECA_, _Measurement Sampler_, _Take Sample_ or `Ctrl+Shift+T`.

[[images/nme-take-measurement-sample.png]]

### Verifying a Captured Measurement Sample

Captured samples should appear in the *Measurement Samples* tree view in the 
_Network Model Editor_. You can validate that the cached frame has measurements by viewing it in the 
editor tool.

[[images/nme-measurement-sample-view.png]]

### Saving a Captured Measurement Sample

Once a measurement sample has been captured, it can be used immediately, or more likely
should be stored for later use and reuse. Particularly when you are troubleshooting, you 
will want to be able to recreate the problem and saving measurement samples is a great way
to accomplish this. To save a measurement sample, simply right-click on the sample in the tree
and click _Save_.

[[images/nme-measurement-sample-save.png]]

### Opening a Previously Saved Measurement Sample

And of course, any sample that is saved to disk can be reimported back into the editor with
_File_, _Open_, _Xml Measurement Sample_ or `Ctrl+Shift+O`.

[[images/nme-open-measurement-sample.png]]

### Selecting an Imported Sample for an Offline Analysis

Whether samples have been captured or imported, you select them for an offline analysis
run by right-clicking on the sample in the tree and selecting _Select for LSE Run_.

[[images/nme-select-sample-for-lse.png]]

### Next Steps

[Use the samples to run an offline analysis](How-to-Work-With-the-Built-In-Offline-Analysis-Tool)
