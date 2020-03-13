Before deployment you have to get two certificates from the DFN:
* Server certificate type X.509 (DFN profile _Web Server_) for the FHIR server
* Server-client certificate type X.509 (DFN profile _802.1X Client_) for the local Business Process Engine to access the FHIR server

Create a deployment folder named `fhir_compose` and copy the folder `dsf-docker-test-setup ▸ ⁨fhir` into it.

## Proxy Configuration
* Add the _DFN CA Certificate_ (full chain needed), the _FHIR Endpoint Server Certificate_ and the _FHIR Endpoint Server Private Key_ to the folder `⁨proxy⁩ ▸ ssl`:
* Filenames have to be:
  * `ca_certificate.pem` for the ca chain
  * `certificate.pem` for the server certificate
  * `private-key.pem` for the server certificate private key

## Database Configuration
* Adapt ⁨`⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties` with a new `org.highmed.dsf.fhir.db.liquibase_user_password` and `org.highmed.dsf.fhir.db.server_user_password`
* Add the _liquibase_user_password_ to `⁨db ▸ conf ▸ ⁨postgress_password⁨`

## App Configuration
* Generate the thumbprint of the local Business Process Engine client certificate using `openssl x509 -noout -fingerprint -sha512 -inform pem -in [certificate-file.pem]`

   `WATCH OUT: thumbprint has to be in lowercase!`

* Create a .p12 keystore of the local Business Process Engine client certificate using `openssl pkcs12 -export -out [store.p12] -inkey [private-key.pem] -in [certificate.pem] -certfile [ca-chain.pem]` and move it into ⁨`⁨app⁩ ▸ ⁨conf⁩`
  
   `WATCH OUT: If the application runs on a machine behind a proxy using TLS Inspection, authentication based on client certificates will not work. TLS Inspection has to be turned off.`

* Replace the file ⁨`app⁩ ▸ ⁨conf⁩ ▸ bundle.xml` with [this file](resources/bundle.xml) and fill the following placeholders with your entries: (This file is only for the test network, the one for production is in development)
  * \<set-your-uuid-here\>
  * \<set-your-thumbprint-here\>
  * \<set-your-identifier-here\> (2x)
  * \<set-your-name-here\>
* Adapt the following settings in the file ⁨`app⁩ ▸ ⁨conf⁩ ▸ config.properties`:
  * `org.highmed.dsf.fhir.webservice.keystore.p12file`
  * `org.highmed.dsf.fhir.webservice.keystore.password`
  * `org.highmed.dsf.fhir.local-user.thumbprints`
  * `org.highmed.dsf.fhir.serverBase` with the base url of the FHIR endpoint service
  * `org.highmed.dsf.fhir.organizationType` with either `MeDIC` or `TTP`
  * `org.highmed.dsf.fhir.local-organization.identifier` with the MeDIC identifier 
* If outgoing connections use a proxy, additionally add the following settings to `⁨app⁩ ▸ ⁨conf⁩ ▸ config.properties`:
  * `org.highmed.dsf.fhir.remote.webservice.proxy.schemeHostPort` with the proxy protocol, url and port
  * `org.highmed.dsf.fhir.remote.webservice.proxy.username`
  * `org.highmed.dsf.fhir.remote.webservice.proxy.password`
* Settings of the Jetty application server can be changed in the file `app⁩ ▸ ⁨conf⁩ ▸ jetty.properties`
* Make sure volumes can be accessed. The Application is run by a user with uid==gid==2101. That means that this user has to be able to read the conf and plugin folder and to read+write+execute the log folder.

## Docker-Compose Configuration
Adapt the file ⁨`⁨docker-compose.yml`:
* Adapt the entry `HTTPS_SERVER_NAME_PORT` with the permanent redirect url for https (<dns-of-endpoint>:<https-port>)
* If the FHIR Endpoint is located on its own machine without the BPE:
  * Remove the network entries with the name `bpe`
  * Adapt the ports to of the entry `proxy ▸ ports` to `80:80` and `443:443`
* Replace the entry of `services ▸ proxy ▸ image` with `docker.pkg.github.com/highmed/highmed-dsf/fhir_proxy:latest`
* Replace the entry of `services ▸ app ▸ image` with `docker.pkg.github.com/highmed/highmed-dsf/fhir:latest`

Adapt the file ⁨`docker-compose.prod.yml`:
* If you need additional entries in the file `/etc/hosts` (e.g. if there is no DNS resolving possible) add them to the field `extra_hosts`
  
## Admission to the HiGHmed WhiteList:
Please contact one of the main developers of the framework to be whitelisted.

## Running
Run `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`
