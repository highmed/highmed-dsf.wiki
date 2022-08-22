## Introduction
The HiGHmed Data Sharing Framework (HiGHmed DSF) implements a distributed process engine based on the BPMN 2.0 and FHIR R4 standards. Within the HiGHmed medical informatics consortium, the DSF is used to support biomedical research with routine data. Every participating site runs a FHIR endpoint (dsf-fhir) accessible by other sites and a business process engine (dsf-bpe) in the local secured network. Authentication between sites is handled using X.509 client/server certificates. The process engines execute BPMN processes in order to coordinate local and remote steps necessary to enable cross-site data sharing and feasibility analyses. This includes access to local data repositories, use-and-access-committee decision support, consent filtering, and privacy preserving record-linkage and pseudonymization.

## Recorded Talks
* GMDS Conference 2020: [Executing Distributed Healthcare and Research Processes – the HiGHmed Data Sharing Framework](https://youtu.be/OzjyqmZZPSA)
* GMDS Conference 2020: [Feasibility Queries in Distributed Architectures – Concept and Implementation in HiGHmed](https://youtu.be/6Pom8KqYhTs)
* GMDS Conference 2020: [A Federated Record Linkage Algorithm for Secure Medical Data Sharing](https://youtu.be/bSEPqzxF8mM)

## Publications
* H. Hund, R. Wettstein, C.M. Heidt, C. Fegeler, _Executing Distributed Healthcare and Research Processes – The HiGHmed Data Sharing Framework_, Stud Health Technol Inform, 278 (2021) 126-133, [doi:10.3233/SHTI210060](https://ebooks.iospress.nl/doi/10.3233/SHTI210060)
* R. Wettstein, H. Hund, I. Kobylinski, C. Fegeler, O. Heinze, _Feasibility Queries in Distributed Architectures – Concept and Implementation in HiGHmed_, Stud Health Technol Inform, 278 (2021) 134-141, [doi:10.3233/SHTI210061](https://ebooks.iospress.nl/doi/10.3233/SHTI210061)
* C.M. Heidt, H. Hund, C. Fegeler, _A Federated Record Linkage Algorithm for Secure Medical Data Sharing_, Stud Health Technol Inform, 278 (2021) 142-149, [doi:10.3233/SHTI210062](https://ebooks.iospress.nl/doi/10.3233/SHTI210062)
* R. Wettstein, H. Hund, C. Fegeler, O. Heinze, _Data Sharing in Distributed Architectures – Concept and Implementation in HiGHmed_, Stud Health Technol Inform, 283 (2021) 111-118, [doi:10.3233/SHTI210548](https://ebooks.iospress.nl/doi/10.3233/SHTI210548)
* H.-U. Prokosch, T. Bahls, M. Bialke, J. Eils, C. Fegeler, J. Gruendner, B. Haarbrandt, C. Hampf, W. Hoffmann, H. Hund, et al. _The COVID-19 Data Exchange Platform of the German University Medicine_, Stud Health Technol Inform, 294 (2022) 674-678, [doi:10.3233/SHTI220554](https://ebooks.iospress.nl/doi/10.3233/SHTI220554)
* R. Wettstein, T. Kussel, H. Hund, C. Fegeler, M. Dugas, K. Hamacher, _Secure Multi-Party Computation Based Distributed Feasibility Queries – A HiGHmed Use Case_, Stud Health Technol Inform, 296 (2022) 41-49, [doi:10.3233/SHTI220802](https://ebooks.iospress.nl/doi/10.3233/SHTI220802)

## General Information
* [Authentication: Client/Server Certificates](Authentication)
* [Network Setup and General Architecture](Network-and-Architecture)

## Code 
* [Writing Code](Writing-Code)
* [Using the GitHub Maven Package Registry](Using-the-Github-Maven-Package-Registry)
* [Adding a new FHIR Resource](Adding-FHIR-Resources)
* [Changing BPMN Processes by Service Task Overwrites](Changing-BPMN-Processes-by-Service-Task-Overwrites)
* [Adding a new MPI Client](Adding-MPI-Clients)
* [Adding a new openEHR Client](Adding-openEHR-Clients)

## Tutorial
* [Implementing BPMN Processes as DSF Process-Plugins](https://github.com/highmed/dsf-process-tutorial)

## Build & Test 
* [Build & Test Project](Build-and-Test-Project)
* [Proxy Test Tool](Proxy-Test-Tool)
* [Release a new version](Release-a-New-Version)

## Releases / Deployment
### Version 0.7.0
* [Configuration Parameters FHIR ReverseProxy](DSF-0.7.0-Configuration-Parameters-FHIR-ReverseProxy)
* [Configuration Parameters FHIR](DSF-0.7.0-Configuration-Parameters-FHIR)
* [Configuration Parameters BPE](DSF-0.7.0-Configuration-Parameters-BPE)
* [NUM-CODEX Upgrade from 0.6.0](DSF-Upgrade-From-0.6.0-to-0.7.0)
* [NUM-CODEX Install](NUM‐CODEX-DSF-0.7.0-Deployment)
* [HiGHmed Upgrade from 0.6.0](DSF-Upgrade-From-0.6.0-to-0.7.0)
* [HiGHmed Install](HiGHmed-DSF-0.7.0-Deployment)

### Older Versions
* [Archive](Deployment-Archive)