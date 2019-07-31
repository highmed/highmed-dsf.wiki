# Deployment of FHIR-Endpoint using Docker

Before deploying you have to build the project using `mvn clean install`.

Additionally, two certificates from the DFN are necessary:
* Server certificate type X.509 (DFN profile _Web Server_) for the FHIR server
* Server-client certificate type X.509 (DFN profile _802.1X User_) for the local Business Process Engine to access the FHIR server

Create a deployment folder and copy the following dsf-folders into it:
* `dsf-docker-test-setup ▸ ⁨fhir`⁩ --> `fhir_compose`
* `dsf-docker⁩ ▸ ⁨fhir_proxy⁩` --> `fhir_proxy`
* `dsf-fhir ▸ dsf-fhir-server-jetty ▸ docker` --> `fhir_app`

## Proxy
* Add the _DFN CA Certificate_ (full chain needed), the _FHIR Endpoint Server Certificate_ and the _FHIR Endpoint Server Private Key_ to the folder `fhir_compose ▸ ⁨proxy⁩ ▸ ssl`
* Adapt the names of the certificates in `fhir_proxy ▸ ⁨conf⁩ ▸ ⁨extra⁩ ▸ host-ssl.conf`

## Database
* Adapt ⁨`fhir_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new _liquibase_user-password_ and _server_user_password_
* Add the _liquibase_user_password_ to `fhir_compose ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Generate the thumbprint of the local Business Process Engine client certificate using `openssl x509 -noout -fingerprint -sha512 -inform pem -in [certificate-file.pem]`
* Create a .p12 file of the local Business Process Engine client certificate using `openssl pkcs12 -export -out [store.p12] -inkey [private-key.pem] -in [certificate.pem] -certfile [ca-chain.pem]` and move it into ⁨`fhir_compose ▸ ⁨app⁩ ▸ ⁨conf⁩`
* Adapt the initial resources in ⁨`fhir_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ bundle.xml`
* Adapt ⁨`fhir_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with the .p12file, the .p12password and the thumbprint
* Set in ⁨`fhir_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` the property serverBase

## Build and Running
* Build the proxy using `docker build -t highmed/fhir_proxy ./fhir_proxy`
* Build the app using `docker build -t highmed/fhir ./fhir_app`
* In the folder `fhir_compose` run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`
