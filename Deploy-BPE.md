# Deployment of the BPE using Docker

Before deploying you have to build the project using `mvn clean install`.

Additionally, two certificates from the DFN are necessary:
* Server certificate type X.509 (DFN profile _Web Server_) for the FHIR server
* Server-client certificate type X.509 (DFN profile _802.1X User_) for the local Business Process Engine to access the FHIR server

Create a deployment folder and copy the following dsf-folders into it:
* `dsf-docker-test-setup ▸ ⁨bpe`⁩ --> `bpe_compose`
* `dsf-docker⁩ ▸ ⁨bpe_proxy⁩` --> `bpe_proxy`
* `dsf-bpe ▸ dsf-bpe-server-jetty ▸ docker` --> `bpe_app`

## Proxy
* Add the _DFN CA Certificate_ (full chain needed), the _BPE Server Client Certificate_ and the _BPE Server Client Private Key_ to the folder `bpe_compose ▸ ⁨proxy⁩ ▸ ssl`
* Adapt the names of the certificates in `bpe_proxy ▸ ⁨conf⁩ ▸ ⁨extra⁩ ▸ host-ssl.conf`

## Database
* Adapt ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new _liquibase_user-password_ and _server_user_password_
* Add the _liquibase_user_password_ to `bpe_compose ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Create a .p12 file of the local Business Process Engine client certificate using `openssl pkcs12 -export -out [store.p12] -inkey [private-key.pem] -in [certificate.pem] -certfile [ca-chain.pem]` and move it into ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩`
* Adapt ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with the .p12file, the .p12password and the thumbprint
* Set in ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` the property serverBase

## Build and Running
* Build the proxy using `docker build -t highmed/bpe_proxy ./bpe_proxy`
* Build the app using `docker build -t highmed/bpe ./bpe_app`
* In the folder `bpe_compose` run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`
