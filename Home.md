## Introduction
The HiGHmed Data Sharing Framework (HiGHmed DSF) implements a distributed process engine based on the BPMN 2.0 and FHIR R4 standards. Within the HiGHmed medical informatics consortium, the DSF is used to support biomedical research with routine data. Every participating site runs a FHIR endpoint (dsf-fhir) accessible by other sites and a business process engine (dsf-bpe) in the local secured network. Authentication between sites is handled using X.509 client/server certificates. The process engines execute BPMN processes in order to coordinate local and remote steps necessary to enable cross-site data sharing and feasibility analyses. This includes access to local data repositories, use-and-access-committee decision support, consent filtering, and privacy preserving record-linkage and pseudonymization.

## Recorded Talks
* GMDS Conference 2020: [Executing Distributed Healthcare and Research Processes – the HiGHmed Data Sharing Framework](https://youtu.be/OzjyqmZZPSA)
* GMDS Conference 2020: [Feasibility Queries in Distributed Architectures – Concept and Implementation in HiGHmed](https://youtu.be/6Pom8KqYhTs)
* GMDS Conference 2020: [A Federated Record Linkage Algorithm for Secure Medical Data Sharing](https://youtu.be/bSEPqzxF8mM)

## Publications
* H. Hund, R. Wettstein, C.M. Heidt, C. Fegeler, Executing Distributed Healthcare and Research Processes – The HiGHmed Data Sharing Framework, Stud Health Technol Inform, 278 (2021) 126-133, [doi:10.3233/SHTI210060](https://ebooks.iospress.nl/doi/10.3233/SHTI210060)
* R. Wettstein, H. Hund, I. Kobylinski, C. Fegeler, O. Heinze, Feasibility Queries in Distributed Architectures – Concept and Implementation in HiGHmed, Stud Health Technol Inform, 278 (2021) 134-141, [doi:10.3233/SHTI210061](https://ebooks.iospress.nl/doi/10.3233/SHTI210061)
* C.M. Heidt, H. Hund, C. Fegeler, A Federated Record Linkage Algorithm for Secure Medical Data Sharing, Stud Health Technol Inform, 278 (2021) 142-149, [doi:10.3233/SHTI210062](https://ebooks.iospress.nl/doi/10.3233/SHTI210062)

## General Information
* [Authentication: Client/Server Certificates](Authentication)
* [Network Setup and General Architecture](Network-and-Architecture)

## Code 
* [Writing Code](Writing-Code)
* [Using the GitHub Maven Package Registry](Using-the-Github-Maven-Package-Registry)
* [Adding a new FHIR Resource](Adding-FHIR-Resources)
* [Adding a new BPMN Process](Adding-BPMN-Processes)
* [Changing BPMN Processes by Service Task Overwrites](Changing-BPMN-Processes-by-Service-Task-Overwrites)
* [Adding a new MPI Client](Adding-MPI-Clients)
* [Adding a new openEHR Client](Adding-openEHR-Clients)

## Build & Test 
* [Build & Test Project](Build-and-Test-Project)
* [Proxy Test Tool](Proxy-Test-Tool)

## Release
* [Release a new version](Release-a-New-Version)

## Deployment
### Using Released Docker Images from the Github Registry
* More information on the latest release and pre build docker images, can be found on the [release page](https://github.com/highmed/highmed-dsf/releases/latest)
* [FHIR Endpoint](Deployment-of-the-FHIR-Endpoint-using-Github-Registry-Images)
* [Business Process Engine](Deployment-of-the-BPE-using-Github-Registry-Images)

### Using Local Docker Images
* [FHIR Endpoint](Deployment-of-the-FHIR-Endpoint-using-Local-Images)
* [Business Process Engine](Deployment-of-the-BPE-using-Local-Images)

### NUM-CODEX Deployment
* [FHIR Endpoint and Business Process Engine](NUM-CODEX-DSF-Deployment)