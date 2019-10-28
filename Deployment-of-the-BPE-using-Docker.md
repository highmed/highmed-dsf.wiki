Before deploying you have to build the project using `mvn clean install` in the root directory.

Additionally, a certificate from the DFN is necessary:
* Server-client certificate type X.509 (DFN profile _802.1X User_). This certificate can be used for server authentication against clients but also as client certificate to authenticate against the local/remote FHIR Enpoints.

Create a deployment folder and copy the following dsf-folders into it:
* `dsf-docker-test-setup ▸ ⁨bpe`⁩ --> `bpe_compose`
* `dsf-docker⁩ ▸ ⁨bpe_proxy⁩` --> `bpe_proxy`
* `dsf-bpe ▸ dsf-bpe-server-jetty ▸ docker` --> `bpe_app`

## Proxy
* Add the _DFN CA Certificate_ (full chain needed), the _BPE Server Client Certificate_ and the _BPE Server Client Private Key_ to the folder `bpe_compose ▸ ⁨proxy⁩ ▸ ssl`:
* Adapt the names of the certificates in `bpe_proxy ▸ ⁨conf⁩ ▸ ⁨extra⁩ ▸ host-ssl.conf`
  * `SSLCertificateChainFile` and `SSLCACertificateFile`  
  * `SSLCertificateFile` 
  * `SSLCertificateKeyFile`

## Database
* Adapt ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new `liquibase_user_password` and `server_user_password`
* Add the `liquibase_user_password` to `bpe_compose ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Create a .p12 keystore containing the local Business Process Engine certificate using `openssl pkcs12 -export -out [store.p12] -inkey [private-key.pem] -in [certificate.pem] -certfile [ca-chain.pem]` and move it into ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩`
* Adapt the following settings in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties`:
  * `webservice.baseUrl` for the FHIR webservice interface
  * `websocket.url` for the FHIR websocket interface
  * `keystore.p12file` and the `keystore.password` for both, the webservice and the websocket interface
  * `camunda_user_password` with a new password
  * `organization.identifier` with the MeDIC identifier
* If outgoing connections use a proxy, additionally uncomment and change the settings:
  * `proxy.schemeHostPort` with the proxy protocol, url and port
  * `proxy.username`
  * `proxy.password`
* Settings of the Jetty application server can be changed in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ jetty.properties`
* If there are additional processes to be deployed, drop them packaged as jar in the folder `bpe_compose ▸ ⁨app⁩ ▸ plugin`
* Adapt the file ⁨`bpe_compose ▸ ⁨docker-compose.yml`:
  * Adapt the entry `HTTPS_SERVER_NAME_PORT` with the permanent redirect url for https
  * If the BPE is located on its own machine without the BPE:
    * Remove the network entries with the name `fhir_bpe`
    * Adapt the ports to of the entry `proxy ▸ ports` to `80:80` and `443:443`
* Adapt the file ⁨`bpe_compose ▸ ⁨docker-compose.prod.yml` the entry `extra_hosts` if you need additional entries in the file `/etc/hosts` (e.g. if the external access ip/domain-name mapping for the local FHIR server is different then the internal network ip/domain-name mapping)

## Build and Running
* Build the proxy using `docker build -t highmed/bpe_proxy ./bpe_proxy`
* Build the app using `docker build -t highmed/bpe ./bpe_app`
* In the folder `bpe_compose` run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`
