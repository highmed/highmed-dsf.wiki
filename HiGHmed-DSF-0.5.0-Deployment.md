This setup guide uses pre-build docker images for DSF Version 0.4.0. This guide is **only** suitable for HiGHmed organizations.

## Prerequisites
### Virtual Machines
* DSF FHIR VM: min. 4 GB RAM, 4 vCPU, 20 GB HDD
* DSF BPE VM: min. 4 GB RAM, 4 vCPU, 20 GB HDD
### Docker / Docker-Compose
Both VMs need latest docker and docker-compose. For the latest install guide see https://docs.docker.com/engine/install and https://docs.docker.com/compose/install

docker:
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

docker-compose (warning: [1.29.2](https://github.com/docker/compose/releases/tag/1.29.2) might not be [latest](https://github.com/docker/compose/releases)):
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Client/Server Certificates
Two Certificates from the DFN PKI are needed, more infos see [Authentication](Authentication)
* Certificate A: DFN PKI Server Certificate (Profile: 'Web Server', Common-Name: Your external DSF FHIR Servers FQDN)
* Certificate B: DFN PKI Client Certificate (Profile: '802.1X Client', Common-Name: Your DSF BPE Servers FQDN)

### Network setup / Network access
For additional information on the network setup see [Network-and-Architecture](Network-and-Architecture).
* The DSF FHIR server needs to be accessible via the internet and able to access the internet without TLS interception.
* The BPE FHIR server should only be accessible by the internal network and able to access your DSF FHIR server via its external FQDN and the internet without TLS interception.

Here is a quick overview of the expected network setup, connections to the fTTP and the local GECCO FHIR server are not listed:

| Source                        | Target                        | Port | Protocol   |
| ----------------------------- | ----------------------------- | ---- | ---------- |
| DSF BPE (lokal)               | DSF FHIR (lokal)              | 443  | https, wss |
| DSF BPE (lokal)               | DSF FHIR (GECCO Transfer Hub)	| 443  | https      |
| DSF FHIR (lokal)              | DSF FHIR (GECCO Transfer Hub)	| 443  | https      |
| DSF FHIR (GECCO Transfer Hub) | DSF FHIR (lokal)              | 443  | https      |


### On-Boarding Excel Spreadsheet
Your are required to fill out the on-boarding Excel spreadsheet, provided with the NUM-CODEX hackathon invite, and send it to the GECCO Transfer Hub.

## Setup
### Prepare Certificates
1. Certificate with DFN PKI Profile 'Web Server' (certificate A)  
    _This certificate will be used as the DSF FHIR servers server certificate (ssl_certificate_file.pem, ssl_certificate_key_file.pem)_
    * Store PEM encoded certificate as `ssl_certificate_file.pem`
    * Store not encrypted, PEM encoded private-key as `ssl_certificate_key_file.pem`

1. Certificate with DFN PKI Profile '802.1X Client' (certificate B)  
    _This certificate will be used as the DSF BPE servers client certificate (client_certificate.pem, client_certificate_private_key.pem) as well as the DSF FHIR servers client certificate (client_certificate.pem, client_certificate_private_key.pem)_
    * Store PEM encoded certificate as `client_certificate.pem`
    * Store encrypted or not encrypted, PEM encoded private-key as `client_certificate_private_key.pem`

### DSF FHIR Server
1. Add Group/User  
    Add group and user used by the DSF FHIR java application. Ubuntu compatible commands below:
    ```
    sudo addgroup --gid 2101 fhir
    sudo adduser --system --no-create-home --uid 2101 --gid 2101 fhir
    ```

1. Download and Extract Config Files  
    Download prepared DSF FHIR server config files and folder structure from https://github.com/highmed/highmed-dsf/wiki/resources/dsf_highmed_fhir_0_5_0.tar.gz
    ```
    cd /opt
    wget https://github.com/highmed/highmed-dsf/wiki/resources/dsf_highmed_fhir_0_5_0.tar.gz
    sudo tar --same-owner -zxvf dsf_highmed_fhir_0_5_0.tar.gz
    ```
    _The `tar` command will unpack the config files at `/opt/fhir` assuming you changed into the `/opt` directory._

1. Verify that the `fhir` system user or group can write into the following folder
   * `/opt/fhir/app/log`