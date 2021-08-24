**TLDR:** Backup Certificates and Private-Keys from 0.4.0 for use in 0.5.0, install 0.5.0 using [HiGHmed DSF 0.5.0 Deployment](HiGHmed-DSF-0.5.0-Deployment)
**TLDR:** Backup your organization DSF identifier, certificates and private-keys, delete 0.4.0 and install 0.5.0 using [HiGHmed DSF 0.5.0 Deployment](HiGHmed-DSF-0.5.0-Deployment).

This upgrade guide is suitable only for HiGHmed organizations. If you are not a member of HiGHmed, see [NUM-CODEX Upgrade](NUM‐CODEX-DSF-Upgrade-From-0.4.0-to-0.5.0).

# Upgrading from 0.4.0
Upgrading the DSF from 0.4.0 to 0.5.0 is essentially equivalent to a fresh installation. The following section lists files and parameters from the 0.4.0 installation you need to backup and than reuse in the 0.5.0 install. 
The requirements to virtual machines, docker, the network-setup between DSF FHIR server and DSF BPE server, firewalls (open ports) and the DMZ setup as well as client and server certificates from the DFN PKI have not changed.