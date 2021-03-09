# Introduction

The Data Sharing Framework (DSF) is a system to exchange data. It consists of two components. The Business Process Engine (BPE) and the FHIR Endpoint (FHIR). Both can be run using Docker containers.
The FHIR Endpoint needs to accept incoming external https connections. Therefore, it should be placed in a DMZ environment. The BPE can be placed in a secured internal network.
Both these containers contain a reverse proxy (accept encrypted connections, forward to the app server), the respective app server and a database server. Details are described at [[Network-and-Architecture]].

This document shows how to either download Docker images or build them locally. In the second section, it shows how to modify necessary configuration files and start the components.


## Prerequisites
We assume a Linux system. For the download path we need git, docker and docker-compose. To build our own images we also need Maven.

Install command:

`apt install docker docker-compose git maven`

