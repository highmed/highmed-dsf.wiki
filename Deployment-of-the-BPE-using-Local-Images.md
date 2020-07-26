Before deploying you have to build the project using `mvn clean install` in the root directory.

Additionally, a certificate from the DFN is necessary:
* Server-client certificate type X.509 (DFN profile _802.1X Client_). This certificate can be used for server authentication against clients but also as client certificate to authenticate against the local/remote FHIR Enpoints.

Create a deployment folder and copy the following dsf-folders into it:
* `dsf-docker-test-setup ▸ ⁨bpe`⁩ --> `bpe_compose`
* `dsf-docker⁩ ▸ ⁨bpe_proxy⁩` --> `bpe_proxy`
* `dsf-bpe ▸ dsf-bpe-server-jetty ▸ docker` --> `bpe_app`

## Proxy
* Add the _DFN CA Certificate_ (full chain needed), the _BPE Server Client Certificate_ and the _BPE Server Client Private Key_ to the folder `bpe_compose ▸ ⁨proxy⁩ ▸ ssl`:
* Default filenames are:
  * `ca_certificate.pem` for the ca chain
  * `certificate.pem` for the server certificate
  * `private-key.pem` for the server certificate private key
* Adapt the filenames if needed in `bpe_proxy ▸ ⁨conf⁩ ▸ ⁨extra⁩ ▸ host-ssl.conf`
  * `SSLCertificateChainFile` and `SSLCACertificateFile`  
  * `SSLCertificateFile` 
  * `SSLCertificateKeyFile`

## Database
* Adapt ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new `org.highmed.dsf.bpe.db.liquibase_user_password` and `org.highmed.dsf.bpe.db.server_user_password`
* Add the `org.highmed.dsf.bpe.db.liquibase_user_password` to `bpe_compose ▸ ⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App
* Create a .p12 keystore containing the local Business Process Engine certificate using `openssl pkcs12 -export -out [store.p12] -inkey [private-key.pem] -in [certificate.pem] -certfile [ca-chain.pem]` and move it into ⁨`bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩`
 
   `WATCH OUT: If the application runs on a machine behind a proxy using TLS Inspection, authentication based on client certificates will not work. TLS Inspection has to be turned off.`

* Adapt the following settings in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties`:
  * `org.highmed.dsf.bpe.fhir.local.webservice.baseUrl` for the FHIR webservice interface
  * `org.highmed.dsf.bpe.fhir.local.websocket.url` for the FHIR websocket interface
  * `keystore.p12file` and the `keystore.password` for both, `org.highmed.dsf.bpe.fhir.local.webservice` and `org.highmed.dsf.bpe.fhir.local.websocket`
  * `org.highmed.dsf.bpe.db.camunda_user_password` with a new password
  * `org.highmed.dsf.bpe.fhir.organization.identifier.localValue` with the MeDIC identifier
* If outgoing connections use a proxy, additionally uncomment and change the settings:
  * `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.schemeHostPort` with the proxy protocol, url and port
  * `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.proxy.username`
  * `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.proxy.password`
* Settings of the Jetty application server can be changed in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ jetty.properties`
* If there are additional processes to be deployed, drop them packaged as jar in the folder `bpe_compose ▸ ⁨app⁩ ▸ plugin`
* Adapt the file ⁨`bpe_compose ▸ ⁨docker-compose.yml`:
  * Adapt the entry `HTTPS_SERVER_NAME_PORT` with the permanent redirect url for https (<dns-of-bpe>:<https-port>)
  * If the BPE is located on its own machine without the FHIR Endpoint:
    * Remove the network entries with the name `fhir_bpe`
    * Adapt the ports to of the entry `proxy ▸ ports` to `80:80` and `443:443`
* Adapt in the file ⁨`bpe_compose ▸ ⁨docker-compose.prod.yml` the entry `extra_hosts` if you need additional entries in the file `/etc/hosts` (e.g. if the external access ip/domain-name mapping for the local FHIR server is different then the internal network ip/domain-name mapping)
* Make sure volumes can be accessed. The Application is run by a user with uid==gid==2202. That means that this user has to be able to read the conf and plugin folder and to read+write+execute the log folder.

### openEHR Client
The openEHR client can be selected by uncommenting the setting `org.highmed.dsf.bpe.openehr.webservice.factory.class` in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` and adding the client jar to the folder `bpe_compose ▸ ⁨app⁩ ▸ plugin`. If the setting remains commented, a default client stub implementation will be used.

The codebase contains the following clients:

  * `org.highmed.openehr.client.impl.OpenEhrClientJerseyFactory`

### Master Patient Index Client
The Master Patient Index client can be selected by uncommenting the setting `org.highmed.dsf.bpe.mpi.webservice.factory.class` in the file `bpe_compose ▸ ⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` and adding the client jar to the folder `bpe_compose ▸ ⁨app⁩ ▸ plugin`. If the setting remains commented, a default client stub implementation will be used.

The codebase contains the following clients:

  * `org.highmed.mpi.client.pdq.MasterPatientIndexClientPdqFactory`

## Build and Running
* Build the proxy using `docker build -t highmed/bpe_proxy ./bpe_proxy`
* Build the app using `docker build -t highmed/bpe ./bpe_app`
* In the folder `bpe_compose` run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`
