# Deployment of FHIR-Endpoint using Docker

Needed folders are:
* dsf-docker-test-setup⁩ ▸ ⁨fhir⁩
* dsf-docker⁩ ▸ ⁨fhir_proxy⁩
* dsf-fhir/dsf-fhir-server-jetty/docker

## Proxy
* Add _DFN CA Certificate_, _Server Certificate_, and _Server Private Key_ to the folder `dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨proxy⁩ ▸ ssl`
* Adapt names of certificates in `dsf-docker⁩ ▸ ⁨fhir_proxy⁩ ▸ ⁨conf⁩ ▸ ⁨extra⁩  ▸ host-ssl.conf`

## Database
* Adapt ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new liquibase_user and server_user password
* Add the liquibase_user password to `dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Generate Thumbprint of Client Certificates using `openssl x509 -noout -fingerprint -sha512 -inform pem -in [certificate-file.crt]`
* Adapt Organization in ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ bundle.xml`
* Create .p12 file of local Business Process Engine using `openssl pkcs12 -export -in [certificate-file.pem] -inkey [key-file.pem] -out [output-file.p12]` and move it into ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩`
* Adapt ⁨`dsf-docker-test-setup⁩ ▸ ⁨fhir⁩ ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with the .p12 file and the thumbprint

## Build and Running
* Build proxy using `docker build -t highmed/fhir_proxy ./dsf-docker/fhir_proxy⁩`
* Build app using `docker build -t highmed/fhir ./dsf-fhir/dsf-fhir-server-jetty/docker⁩`
* Run using `docker-compose -f ./dsf-docker-test-setup/fhir/docker-compose.yml up`⁩
