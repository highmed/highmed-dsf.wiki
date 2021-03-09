# Introduction

The Data Sharing Framework (DSF) is a system to exchange data. It consists of two components. The Business Process Engine (BPE) and the FHIR Endpoint (FHIR). Both can be run using Docker containers.
The FHIR Endpoint needs to accept incoming external https connections. Therefore, it should be placed in a DMZ environment. The BPE can be placed in a secured internal network.
Both these containers contain a reverse proxy (accept encrypted connections, forward to the app server), the respective app server and a database server. Details are described at [[Network-and-Architecture]].
