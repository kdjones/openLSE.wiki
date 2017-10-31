The _Network Model Editor_ has the ability to establish a metadata connection 
with openECA over GEP in order to read and create measurements. The connection
string specifying the IP address, port number, and interface of the openECA server 
[must be set appropriately](Configuring-the-Network-Model-Editor-for-Modeling) 
before a metadata connection can be established.
Once configured, a metadata connection can be established by simply selecting
_openECA_, _Connect_ or `Ctrl+Shift+C` as shown in the picture below:

[[images/nme-openeca-connect.png]]

Once a connection is established, the metadata can be refreshed by selecting
_openECA_, _Refresh Metadata_ or `Ctrl+Shift+R`. This operation will be necessary if new
measurements are created by the _Network Model Editor_ and the freshly minted
GUIDs need to be mapped to the network model.