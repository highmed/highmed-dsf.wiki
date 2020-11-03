## Introduction
The HiGHmed Data Sharing Framework (HiGHmed DSF) implements a distributed process engine based on the BPMN 2.0 and FHIR R4 standards. Within the HiGHmed medical informatics consortium, the DSF is used to support biomedical research with routine data. Every participating site runs a FHIR endpoint (dsf-fhir) accessible by other sites and a business process engine (dsf-bpe) in the local secured network. Authentication between sites is handled using X.509 client/server certificates. The process engines execute BPMN processes in order to coordinate local and remote steps necessary to enable cross-site data sharing and feasibility analyses. This includes access to local data repositories, use-and-access-committee decision support, consent filtering, and privacy preserving record-linkage and pseudonymization.
* An introduction about the framework can be found on [YouTube](https://www.youtube.com/watch?v=OzjyqmZZPSA).
* Another [presentation](https://www.youtube.com/watch?v=6Pom8KqYhTs) gives a short explanation about the incorporated feasibility process.

## General Information
* [Authentication: Client/Server Certificates](Authentication)

## Code 
* [Writing Code](Writing-Code)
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
### Using Local Docker Images
* [FHIR Endpoint](Deployment-of-the-FHIR-Endpoint-using-Local-Images)
* [Business Process Engine](Deployment-of-the-BPE-using-Local-Images)

### Using Released Docker Images from the Github Registry
* [FHIR Endpoint](Deployment-of-the-FHIR-Endpoint-using-Github-Registry-Images)
* [Business Process Engine](Deployment-of-the-BPE-using-Github-Registry-Images)
