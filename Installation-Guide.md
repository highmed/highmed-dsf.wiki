# Introduction

The Data Sharing Framework (DSF) is a system to exchange data. It consists of two components. The Business Process Engine (BPE) and the FHIR Endpoint (FHIR). Both can be run using Docker containers.
The FHIR Endpoint needs to accept incoming external https connections. Therefore, it should be placed in a DMZ environment. The BPE can be placed in a secured internal network.
Both these containers contain a reverse proxy (accept encrypted connections, forward to the app server), the respective app server and a database server. Details are described at [[Network-and-Architecture]].

This document shows how to either download Docker images or build them locally. In the second section, it shows how to modify necessary configuration files and start the components.


## Prerequisites
We assume a Linux system on which you have root permissions. For the download path we need git, docker and docker-compose. To build our own images we also need Maven.

Get root permissions
`sudo su`

Install command:

`apt install docker docker-compose git maven`

## Step 1: Docker Images
Clone the highmed-dsf repository to get source code and configuration files:
Command: `git clone https://github.com/highmed/highmed-dsf`

### Option A: Downloading Docker Images
Using this option is faster but will not generate Test certificates to run local tests.
Pre-made docker images can be downloaded from ghcr:
Commands:
`docker pull ghcr.io/highmed/bpe:0.4.0`
`docker pull ghcr.io/highmed/bpe_proxy:0.4.0`
`docker pull ghcr.io/highmed/fhir:0.4.0`
`docker pull ghcr.io/highmed/fhir_proxy:0.4.0`

### Option B: Building Docker Images
Maven is a tool to automatically build the project from source code. Using maven, the project can be compiled in a single step. This takes about 20 minutes.
`mvn clean install`
After compilation is successful, the docker images can be created in dsf-docker-test-setup
Command: 
`./docker-build.sh`


## Configuration files

> dsf-docker-test-files
> > docker-build.bat (Make docker containers for Windows)

> > docker-built.sh (Make docker containers for Linux) 

> > fhir
> > > docker-compose.prod.yml

> > > docker-compose.yml

> > > app

> > > > conf 

> > > > > jetty.properties

> > > > > log4j2.xml

> > > > > test-client_certificate.p12

> > > > > config.properties

> > > > > bundle.xml

> > > > log

> > > > > README.md

> > > > > > db

> > > > > > > conf

> > > > > > > > postgres_password (Database password)

> > > proxy

> > > > ssl 

> > > > > README.md

> > > > > ca_certificate.pem

> > > > > certificate.pem (This is the test certificate file. It should be replaced by your DFN certificate file.)

> > > > > private-key.pem

> > bpe

> > > app

> > > > conf 

> > > > > jetty.properties

> > > > > log4j2.xml

> > > > > test-client_certificate.p12

> > > > > config.properties

> > > > > bundle.xml

> > > > last_event

> > > > log

> > > > > README.md

> > > > plugin

> > > > process

> > > db

> > > > conf

> > > > > postgres_password (Database password)

> > > proxy

> > > > ssl 

> > > > > README.md

> > > > > ca_certificate.pem

> > > > > certificate.pem (This is the test certificate file. It should be replaced by your DFN certificate file.)

> > > > > private-key.pem


## FHIR Endpoint Configuration
Add the certificate in fhir/proxy/ssl. If you did step 1b the test certificate will already be there
In fhir/app/conf/config.properties
You can change the internal database password:
Set org.highmed.dsf.fhir.db.liquibase_user_password and org.highmed.dsf.fhir.db.server_user_password
This password needs to be in fhir/db/conf/postgres_password as well
Generate a key store 
`openssl pkcs12 -export -out [client_certificate.p12] -inkey [private-key.pem] -in [client_certificate.pem] -certfile [chain.txt]`
In fhir/app/conf/bundle.xml:
Command: `certtool --fingerprint --hash=sha512 --infile=client_certificate.pem or openssl x509 -noout -fingerprint -sha512 -inform pem -in [certificate-file.pem]`
Add this result as thumbprint in bundle.xml
Also add identifier, name and uuid

In file fhir/app/conf/config.properties:
* org.highmed.dsf.fhir.webservice.keystore.p12file 
* org.highmed.dsf.fhir.webservice.keystore.password 
* org.highmed.dsf.fhir.local-user.thumbprints
Keystore file, ist password and the thumbprint from above

* org.highmed.dsf.fhir.serverBase with the base url of the FHIR endpoint service 
* org.highmed.dsf.fhir.organizationType with either MeDIC or TTP 
* org.highmed.dsf.fhir.local-organization.identifier
FHIR endpoint url, organisation type and identifier

If a proxy server is necessary for outgoing connections:
* org.highmed.dsf.fhir.remote.webservice.proxy.schemeHostPort with the proxy protocol, url and port 
* org.highmed.dsf.fhir.remote.webservice.proxy.username 
* org.highmed.dsf.fhir.remote.webservice.proxy.password

In file fhir/docker-compose.yml
Here, we need the information how the fhir endpoint can accessed from the outside.
`HTTPS_SERVER_NAME_PORT`
Your server name and port

If you have downloaded docker images, you need to change the image names in this file. highmed/fhir to ghcr.io/highmed/fhir. And highmed_fhir_proxy to ghcr.io/highmed/fhir_proxy

Start the FHIR endpoint
The FHIR endpoint can be started using docker-compose.

In fhir

Command: 

`docker-compose up`


# BPE configuration

Certificates: If 1a was performed the test certificate will be found under bpe/proxy/ssl (Files ca_certificate.pem, certificate.pem, private-key.pem) For production use the files need to be replaced with the DFN X.509 certificate.
Command: `openssl pkcs12 -export -out [client_certificate.p12] -inkey [private-key.pem] -in [client_certificate.pem] -certfile [chain.txt]`
Move `client_certificate.p12` to bpe/app/conf

In File bpe/app/conf/config.properties
* `org.highmed.dsf.bpe.fhir.local.webservice.baseUrl`
Url of the BPE server. For 
* `org.highmed.dsf.bpe.fhir.local.websocket.url`
use the baseUrl with an additional
keystore.p12file and the keystore.password
use the password that you typed when running the openssl command
* `org.highmed.dsf.bpe.db.camunda_user_password`
A new password for the database user
* `org.highmed.dsf.bpe.fhir.organization.identifier.localValue`
The MeDIC identifier of your organisation
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.schemeHostPort` 
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.proxy.username`
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.proxy.password`
This is only needed if you use a proxy server for outgoing connections.

In file bpe/docker-compose.yml
* `HTTPS_SERVER_NAME_PORT`
Your server name and port

If you have downloaded docker images, you need to change the image names in this file. highmed/bpe to ghcr.io/highmed/bpe. And highmed_bpe_proxy to ghcr.io/highmed/bpe_proxy

Start the bpe server

In bpe

Command: `docker-compose up`


# Update 0.3.0 to 0.4.0

If you already have 0.3.0 running, you should stop the docker-compose processes of both bpe and the fhir endpoint.
Then, database volumes should be deleted. The volume is defined in the docker-compose files. The default location is 
`/var/lib/postgresql/data`

