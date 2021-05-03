# NUM CODEX DSF Deployment
This setup guide uses pre-build docker images for DSF Version 0.4.0.

## Prerequisites
### Virtual Machines
* DSF FHIR VM: min. 4 GB RAM, 4 vCPU, 40 GB HDD
* DSF BPE VM: min. 4 GB RAM, 4 vCPU, 40 GB HDD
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

docker-compose (warning: 1.29.1 might not be latest):
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Client/Server Certificates
Two Certificates from the DFN PKI are needed, more infos see [Authentication](Authentication)
* DFN PKI Server Certificate (Profile: 'Web Server', Common-Name: Your external DSF FHIR Servers FQDN)
* DFN PKI Client Certificate (Profile: '802.1X Client', Common-Name: Your DSF BPE Servers FQDN)

### Network setup / Network access
For additional information on the network setup see [Network-and-Architecture](Network-and-Architecture).
* The DSF FHIR server needs to be accessible via the internet and able to access the internet without TLS interception.
* The BPE FHIR server should only be accessible by the internal network and able to access your DSF FHIR server via its external FQDN and the internet without TLS interception.

## Setup
### DSF FHIR Server
1. Add Group/User  
    Add group and user used by the DSF FHIR java application. Ubuntu compatible commands below:
    ```
    sudo addgroup --gid 2101 fhir
    sudo adduser --system --no-create-home --uid 2101 --gid 2101 fhir
    ```

1. Download and Extract Config Files  
    Download prepared DSF FHIR server config files and folder structure from https://github.com/highmed/highmed-dsf/wiki/resources/dsf_fhir_0_4_0.tar.gz
    ```
    cd /opt
    wget https://github.com/highmed/highmed-dsf/wiki/resources/dsf_fhir_0_4_0.tar.gz
    sudo tar --same-owner -zxvf dsf_fhir_0_4_0.tar.gz
    ```

1. Modify Config Files  
    TODO

1. Start DSF FHIR Server  
    TODO

### DSF BPE Server
1. Add Group/User 
    Add group and user used by the DSF BPE java application. Ubuntu compatible commands below:
    ```
    sudo addgroup --gid 2202 bpe
    sudo adduser --system --no-create-home --uid 2202 --gid 2202 bpe
    ```
1. Download and Extract Config Files  
    Download prepared DSF FHIR server config files and folder structure from https://github.com/highmed/highmed-dsf/wiki/resources/dsf_bpe_0_4_0.tar.gz
    ```
    cd /opt
    wget https://github.com/highmed/highmed-dsf/wiki/resources/dsf_bpe_0_4_0.tar.gz
    sudo tar --same-owner -zxvf dsf_bpe_0_4_0.tar.gz
    ```

1. Modify Config Files  
    TODO

1. Start DSF BPE Server  
    TODO

1. Verify DSF BPE Startup  
    TODO

1. Stop DSF BPE Server  
    TODO

1. Add DSF Processes  
    TODO

1. Start DSF BPE Server  
    TODO

1. Verify DSF BPE Startup  
    TODO