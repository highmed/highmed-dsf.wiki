**TLDR:** Backup your organization DSF identifier, certificates and private-keys, delete 0.4.0 and install 0.5.0 using [NUM‐CODEX DSF 0.5.0 Deployment](NUM‐CODEX-DSF-0.5.0-Deployment)

This upgrade guide is not suitable for HiGHmed organizations. If you are a member of HiGHmed, see [HiGHmed DSF upgrade from 0.4.0 to 0.5.0](HiGHmed-DSF-Upgrade-From-0.4.0-to-0.5.0).

# Upgrading from 0.4.0
Upgrading the DSF from 0.4.0 to 0.5.0 is essentially equivalent to a fresh installation. The following section lists files and parameters from the 0.4.0 installation you need to backup and than reuse in the 0.5.0 install. 
The requirements to virtual machines, docker, the network-setup between DSF FHIR server and DSF BPE server, firewalls (open ports) and the DMZ setup as well as client and server certificates from the DFN PKI have not changed.