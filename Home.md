## openLSE

### About
_openLSE_ is open source, positive sequence and three-phase linear state estimator for real-time synchrophasor data.
Structurally it contains a service wrapper for the core algorithms, a console app for monitoring and debugging
as well as an offline modeling and analysis tool. _openLSE_ is designed to work with the _openECA_ or any vendor 
tool that can act as an _openECA_ server.

### History
The core estimation algorithms were developed by Kevin Jones as a student at Virginia Tech under the auspices of
a DOE Technology Demonstration project from 2009 through 2013. The algorithm and offline modeling and analysis tool
were contually refined and then later integrated with the _openECA_ as part of another DOE sponsored initiative
for synchrophasor application commercialization that run from 2015 through 2017.

### Installation
  * [_openECA_](https://github.com/GridProtectionAlliance/openECA/releases) should be installed and configured before installing and configuring the _openLSE_
  * Next, install [_openLSE_](Installing-openLSE)

### Procedures
  * [Deployment Procedure](Deployment-Procedure)
  * [Modeling Procedure](Modeling-Procedure)

### How-To
  * How to [establish a MetaData connection to openECA](Establish-a-MetaData-Connection-to-openECA) with the Network Model Editor
  * How to [create a model collection file](Creating-a-Model-Collection-File)


* User defined types imported, [learn more...](Importing-the-openLSE-User-Defined-Types-into-openECA)
* User defined (input) mappings created, [learn more...](Creating-User-Defined-Mappings-for-openLSE)
* User defined (input) mappings created, [learn more...](Creating-User-Defined-Mappings-for-the-Measurement-Sampler)
* User defined (output) mappings created, [learn more...](Creating-User-Defined-Mappings-for-openLSE)
* openLSE restarted

### Dependencies
  * [Synchrophasor Analytics](https://github.com/kdjones/lse)
  * [openECA](https://github.com/GridProtectionAlliance/openECA)
  * [Grid Solutions Framework](https://github.com/GridProtectionAlliance/gsf)