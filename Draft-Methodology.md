To test that we've achieved the creation of a useful tool for securing and managing endpoints (mostly virtual in Proxmox), we will build and test using the following setup.

## Virtual Machines in the cyber.local Proxmox
<img width="1608" height="660" alt="image" src="https://github.com/user-attachments/assets/9ecf92c2-f734-4b4d-9ff1-29f0017281b1" /><br/>

* Backend Server - Debian 13 VM
* Mgmt Box - Xubuntu
* Test Endpoint 01 - Windows 11
* Test Endpoint 02 - Debian 13

## Demonstration of Project Completion
To show that we have achieved the level of technical completeness that we strive to have done during this semester, we will run the following tasks through the management system:
* Check for, and apply updates on both endpoints
* Start and stop one or more services on both endpoints
* Examine scheduled tasks on the Windows endpoint to spot a (planted) malicious one
* Audit crontab entries from the Debian box to show a (planted) "malicious" script
* Grab the IP address of each endpoint via the OS, and also the Proxmox hypervisor (via guest-tools)