### Deployment Procedure

1. [Install openECA](https://github.com/GridProtectionAlliance/openECA/releases)
2. [Connect PMU Data streams to openECA](Connecting-PMU-Data-Streams-to-openECA)  
3. [Install openLSE (Service, Console, and Network Model Editor)](Installing-openLSE)
4. [Configure the Network Model Editor for Modeling](Configure-the-Network-Model-Editor-for-Modeling)
5. [Build the Network Model](Modeling-Procedure)
6. [Configure the Measurement Sampler for Offline Analysis](Configure-the-NME-Measurement-Sampler-for-Offline-Analysis)
7. Validate the Network Model with Offline Analysis
8. [Create and Map Output Measurements and Metadata](Modeling-Procedure)
9. [Configure the openLSE for Operation](Configure-the-openLSE-for-Operation)
10. Restart the openLSE service and check the openECA Manager and Console for data.

#### Deploying Grafana for Dashboard Visualization

1. [Install openHistorian](https://github.com/GridProtectionAlliance/openHistorian/releases)
2. Establish GEP Subscription to openHistorian from openECA
3. [Install Grafana](https://grafana.com/get)
4. [Install openHistorian Grafana Plugin](https://grafana.com/plugins/gridprotectionalliance-openhistorian-datasource)
5. Import Default Performance Metrics Dashboard

#### Forwarding Results
The default architecture of the _openLSE_ returns all computed results to _openECA_ via a GEP connection. GEP is the recommended
protocol for moving computed LSE results away from openECA. The Subscriber can specifically request only the results using the
FILTER statement in the Connection String by adding the following validator to the clause:

	Device LIKE %LSE!%

