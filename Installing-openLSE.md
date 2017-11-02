To install openLSE, first [download the latest release](https://github.com/kdjones/openLSE/releases) from GitHub.

Once downloaded, unzip the package.

[[images/openlse-setup-00-run.png]]

Run the _openLSEServiceSetup_ installer.

[[images/openlse-setup-01.png]]

To install, you will need to accept the EULA.

[[images/openlse-setup-02-eula.png]]

The _openLSE_ installer allows you to install:
* openLSE Service and Console (_Real-Time_)
* Network Model Editor (_Modeling and Analysis_)
* Both

The purpose of this feature is to be able to install the Network Model Editor on machines adjacent to the real-time computation.

[[images/openlse-setup-03-custom.png]]

Once selected, the installer will install the software, start the service, and provide you with a confirmation of a successful installation.

[[images/openlse-setup-04-finish.png]]

To verify that the service is running, you can utilize the openLSE Console. You should see the following error
messages for a successfully installation since no configuration currently exists.

[[images/openlse-setup-05-verify.png]]

### Next Steps
* [Configure the Network Model Editor for Modeling](Configure-the-Network-Model-Editor-for-Modeling)