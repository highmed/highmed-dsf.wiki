# Deployment of FHIR-Endpoint using Docker

Needed folders are:
* dsf-docker-test-setup⁩ ▸ ⁨fhir⁩
* dsf-docker⁩ ▸ ⁨fhir_proxy⁩
* dsf-fhir ▸ dsf-fhir-server-jetty ▸ docker

Needed certificates from DFN:
* Server certificate type X.509 (DFN profile _Web Server_) for the FHIR server
* Server-client certificate type X.509 (DFN profile _802.1X User_) to access the FHIR server

Before deploying you have to follow the section _Manual Integration Testing (local with Docker)_ in the readme.

## Proxy
* Add the _DFN CA Certificate_, the FHIR Endpoint _Server Certificate_ and the FHIR Endpoint _Server Private Key_ to the folder `dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨proxy⁩ ▸ ssl`
* Adapt the names of the certificates in `dsf-docker⁩ ▸ ⁨fhir_proxy⁩ ▸ ⁨conf⁩ ▸ ⁨extra⁩  ▸ host-ssl.conf`

## Database
* Adapt ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new liquibase_user and server_user password
* Add the liquibase_user password to `dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Generate the Thumbprint of the local Business Process Engine client certificate using `openssl x509 -noout -fingerprint -sha512 -inform pem -in [certificate-file.crt]`
* Adapt the initial resources in ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ bundle.xml`
* Create a .p12 file of the local Business Process Engine client certificate using `openssl pkcs12 -export -in [certificate-file.pem] -inkey [key-file.pem] -out [output-file.p12]` and move it into ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩`
* Adapt ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with the .p12 file and the thumbprint

## Build and Running
* Build the proxy using `docker build -t highmed/fhir_proxy ./dsf-docker/fhir_proxy⁩`
* Build the app using `docker build -t highmed/fhir ./dsf-fhir/dsf-fhir-server-jetty/docker⁩`
* In the folder `dsf-docker-test-setup⁩ ▸ fhir` run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`