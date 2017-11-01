### Deployment Procedure

* [Install openECA](https://github.com/GridProtectionAlliance/openECA)
* [Connect PMU Data streams to openECA](Connecting-PMU-Data-Streams-to-openECA)  
* [Install openLSE (Service, Console, and Network Model Editor)](Installing-openLSE)
* [Configure the Network Model Editor for Modeling](Configure-the-Network-Model-Editor-for-Modeling)
* [Build the Network Model](Modeling-Procedure)
* [Configure the Measurement Sampler for Offline Analysis](Configure-the-NME-Measurement-Sampler-for-Offline-Analysis)
* Validate the Network Model with Offline Analysis
* [Create and Map Output Measurements and Metadata](Modeling-Procedure)
* [Configure the openLSE for Operation](Configure-the-openLSE-for-Operation)
* Restart the openLSE service and check the openECA Manager and Console for data.

#### Deploying Grafana for Dashboard Visualization

* [Install openHistorian](https://github.com/GridProtectionAlliance/openHistorian)
* Establish GEP Subscription to openHistorian from openECA
* [Install Grafana](https://grafana.com/get)
* [Install openHistorian Grafana Plugin](https://grafana.com/plugins/gridprotectionalliance-openhistorian-datasource)
* Import Default Performance Metrics Dashboard

#### Forwarding Results
The default architecture of the _openLSE_ returns all computed results to _openECA_ via a GEP connection. GEP is the recommended
protocol for moving computed LSE results away from openECA. The Subscriber can specifically request only the results using the
FILTER statement in the Connection String by adding the following validator to the clause:

	Device LIKE %LSE!%

