The `Network Model Editor` has the ability to establish a metadata connection 
with openECA over GEP in order to read and create measurements. The connection
string specifying the IP address, port number, and interface of the openECA server 
[must be set appropriately](Configuring-the-NME-Measurement-Sampler-for-Offline-Analysis) 
before a metadata connection can be established.
Once configured, a metadata connection can be established by simply selecting
`openECA --> Connect` as shown in the picture below:

[[images/nme-openeca-connect.png]]

Once a connection is established, the metadata can be refreshed by selecting
`openECA --> Refresh Meta Data`. This operation will be necessary if new
measurements are created by the `Network Model Editor` and the freshly minted
GUIDS need to be mapped to the network model.