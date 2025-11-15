# Review of existing solutions for VM/workstation management (updates/patches, configuration issues)
We feel as though our project idea should combine aspects of a SIEM product (Security information event management) and also elements of more general endpoint management platforms. Thus, we've separated our comparison into the two categories, and included some products that also offer general antivirus features.

## Patch mgmt / general endpoint management / AV
### ManageEngine (https://www.manageengine.com/products/desktop-central/patch-management-uem.html)
* ManageEngine's patch management pushes patches to endpoints, and allows for easy audits to meet compliance requirements.
* A type of EDR Has features that allow you to push patches to endpoints + allows you to quickly inventory and audit system configs (helpful to ensure environments is up to code in terms of compliance)
* It supports Windows, Linux, MacOS, and mobile platforms.
* Patch Management can be combined with Endpoint Central for more general management tasks of an endpoint inventory, offering software deployment, OS configuration, remote control, etc.
* Aimed at small to large businesses (relatively affordable price plans)
  * Has a free 30-day trial version for smaller environments (5 techs + 25 devices)
  * You will need to pay in order to continue use and gain full access to this service
* Forum users indicate that this is a useful tool at an affordable price, but support may not be 100% there all the time for when you need it.
* Proprietary software → Users rely on service to work properly
* Available both via Cloud or on Prem


### Azure Arc (https://learn.microsoft.com/en-us/azure/azure-arc/overview)
* Hybrid (Multi-Cloud + On-Site) management platform that helps to consolidate Windows Environments used by DevOps and IT teams.
* Some basic features are free for servers that already support Azure Arc (Windows Servers + Azure-ARC enabled Kubernetes clusters) which includes Inventory, management, and some VM management services.
  * Additional features include security, governance, and monitoring tools that can be added to your environment at extra costs.
* Aimed at medium or larger organizations that need to manage more complex environments that may span across multiple sites and cloud platforms
* One notable feature is that Azure Arc is able to integrate into hypervisors such as VMware vSphere to provide centralized management.
* Service appears to be complex and requires a rather steep learning curve in order to use it to its full potential.


### NinjaOne (https://www.ninjaone.com/)
* Remote Cloud Monitoring and Management Software, useful for automating, managing, and remediating IT tasks across a large number of workstations
* Aimed at medium to large scale organisations
* Can provide an inventory of systems for management
  * Provides system info as well as status alerts for running system updates as well as basic alerts if your system’s antivirus is disabled or if it is missing some security patches
* Has ticketing and remote desktop support features (also ability to create and run scripts on user endpoints)
* Offers free trial, then you must pay a subscription in order to continue managing your environment

### AutoMox (https://www.automox.com/)
* Cloud-based RMM tool used to implement patch management and monitoring for endpoint devices (Windows, MacOS, Linux)
* Aimed at small/medium/large businesses
* Free trial but you will need to pay subscription for full use
* Can run some automations and scheduled tasks using PowerShell and Bash Scripts
* Similar to NinjaOne in feature set (ex. Dashboard Inventory + alerts for systems, can run scripts and automations for patch management as well as remote access to endpoint systems for support via Splashtop remote desktop)

### FleetDM (https://fleetdm.com/)
* Open Source device monitoring and management platform
* Offers free and paid plan options (that include additional features and support options)
  * Local host (free) and Cloud Hosted options available
* Mainly uses OSQuery to manage its environment, which is an open source tool used to acquire and monitor endpoint system information as well as generate alerts for security issues detected.
* Supports Windows, Linux, MacOS, as well as Also allows for Mobile Device Management (MDM)
* FleetDM’s API can be integrated with platforms such as Ansible to run automation tasks as well as scripts in response to specific system activities or security alerts

### BitDefender (https://www.bitdefender.com/en-us/business/)
* Computer Antivirus solution available for Windows, Linux, and MacOS
* Offers a free/basic option that includes virus scanning and real time protection
  * Paid premium option offers additional features that include VPNs, password managers as well as ransomware protection/prevention measures.
  * This version can be run local hosts
* Also a paid cloud version (Bitdefender Central) for small-large businesses which provides similar features to above but allows for centralized management
  * Offers Managed Detection and Response (MDR) as well as Extended Detection and Response (XDR) Capabilities
  * This version of Bitdefender offers a dashboard that allows you to view an inventory of your systems managed by your organization
  * An agent is installed onto each endpoint system to allow centralized management
  * Bitdefender Central also allows you to view the status of systems as well as run automations used generate reports on the health of an organization’s managed devices

### Ivanti Security Controls (https://forums.ivanti.com/s/security-controls?language=en_US) (Specifically mentioned vCenter snapshot support!!) 
* Offers features for endpoint patching and management, software deployment, as well as remote desktop capabilities for support
* Supports Windows, Linux, and MacOS platforms
* Also offers features that allow it to be integrated with virtualization environments such as vCenter/VMWare (can take snapshots
* Free trial is available, but you need to pay for full version and to use software after trial expires
* Can be local hosted within a Windows Server Environment or run via cloud application
* Uses agents installed on endpoint system that report back to a central server for management of system monitoring and alerts

### BatchPatch (https://batchpatch.com/)
* BatchPatch offers Windows-only patching management for Windows clients that are Win10/Srv2016 and newer.
* Uses PsExec to connect to the managed hosts, so no endpoint program is needed on each one.

## SIEM Tools
1. Wazuh
2. ELK Stack
3. Splunk
4. MS Sentinel
5. CrowdStrike 
6. ManageEngine Log360

## Our desired functions
* Report on updates applied, ensure endpoints have an auto-update method (`unattended-upgrades` on Debian*, GPO for auto Win update, etc)
* Integrate with hypervisor(s) to ensure snapshots of virtualized endpoints
* Scan endpoints for nonstandard configurations, or configurations that don't match package suggestions (e.g. weird `/etc/ssh/sshd_config`), without generating a ton of alerts & alert fatigue like some SIEM tools can do
