The _openECA_ is the data source for the _openLSE_ and must be installed and configured before the _openLSE_
can be used. Part of configuration is establishing the PMU data streams that will ultimately feed the 
_openLSE_. There are two options for streaming data to the _openECA_: (1) a Subscription over Gateway Exchange 
Protocol (GEP) or (2) one or more connections through C37.118.

### Connecting using GEP (preferred)
Establishing a subscription style connection using GEP with openECA is quick and simple. From the 
openECA Manager, select _Devices_ and then _Add Gateway Subscription_. On the following page, you'll
be prompted for several inputs. The most important ones are the Host (the IP Address of the Publisher)
and the Port (the dataPublisherPort of the Publisher). Click _Next_ and _Save_ to establish the connection.
One item worth noting specifically is that if the Publisher is using an older build of GEP then you may need
to display compression in the connection string. More detailed information about GEP can be found [here](https://github.com/GridProtectionAlliance/gsf/wiki).

### Connecting using C37.118
Connecting one or more streams via C37.118 is slightly more involved that establishing a GEP connection.
The process for this involves using the _PMU Connection Tester_ that ships with the openECA to establish
a connection with the target device(s) and save both a configuration file and a connection file. These
two files can then be imported into openECA using the _Devices_: _Add Phasor Device Wizard_ menu. More
detailed instructions for this procedure can be found [here](https://github.com/GridProtectionAlliance/openPDC/wiki).

### Next Steps
* [Install openLSE (Service, Console, and Network Model Editor)](Installing-openLSE)