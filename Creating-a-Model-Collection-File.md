The `Network Model Editor` can import data exported through the `hdbexport` utility in order to compose 
a network model that the openLSE can read. However, in order to do this, the `Network Model Editor` 
utilizes a *model collection file* that aggregates all of the exported text files by providing a 
collection of absolute paths to each of the files. An example model collection file is shown below.

    <?xml version="1.0" encoding="utf-8"?>
     <ModelFiles xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
       <area>..\area.txt</area>
       <cb>..\cb.txt</cb>
       <cb_extension>..\cb_extension.txt</cb_extension>
       <co>..\co.txt</co>
       <dv>..\dv.txt</dv>
       <ln>..\ln.txt</ln>
       <ln_extension>..\ln_extension.txt</ln_extension>
       <nd>..\nd.txt</nd>
       <nd_extension>..\nd_extension.txt</nd_extension>
       <cp>..\cp.txt</cp>
       <cp_extension>..\cp_extension.txt</cp_extension>
       <st>..\st.txt</st>
       <xf>..\xf.txt</xf>
       <xf_extension>..\xf_extension.txt</xf_extension>
       <xfmr>..\xfmr.txt</xfmr>
       <tapty>..\tapty.txt</tapty>
       <line>..\line.txt</line>
     </ModelFiles>

You will need to add the full path to each file inside the appropriate XML tags. 
The tags are associated with each of the required EMS records. 
The _extension_ files contain measurement mapping information the network model. 
For the _extension_ files, you will need to create placeholder files if you haven't 
[created your mapping information yet](Create-Extension-Files-for-Mapping-Measurements-to-the-Model). Note that this mapping is conceptually 
different than the _user defined mappings_ needed by openECA. The placeholder 
files will require headers but can otherwise be empty. 
Headers can be found in the pattern files [here](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern).
* [`cb_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cb_extension.pattern) (_Circuit Breaker_)
* [`ln_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/ln_extension.pattern) (_Line Segment_)
* [`nd_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/nd_extension.pattern) (_Node_)
* [`cp_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/cp_extension.pattern) (_Shunt_)
* [`xf_extension`](https://github.com/kdjones/lse/tree/master/Source/Libraries/SynchrophasorAnalytics/Hdb/Scripts/Pattern/xf_extension.pattern) (_Transformer_)

### Next Steps
* [Create _Extension Files_ for Mapping Measurements to the Model](Create-Extension-Files-for-Mapping-Measurements-to-the-Model)