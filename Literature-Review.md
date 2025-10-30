# Review of existing solutions for VM/workstation management (updates/patches, configuration issues)
We feel as though our project idea should combine aspects of a SIEM product (Security information event management) and also elements of more general endpoint management platforms. Thus, we've separated our comparison into the two categories, and included some products that also offer general antivirus features.

## Patch mgmt / general endpoint management / AV
1. ManageEngine (https://www.manageengine.com/products/desktop-central/patch-management-uem.html)
2. Azure Arc / Other MS products? (https://learn.microsoft.com/en-us/azure/azure-arc/overview)
3. NinjaOne (https://www.ninjaone.com/)
4. AutoMox (https://www.automox.com/)
5. FleetDM (https://fleetdm.com/)
6. BitDefender (https://www.bitdefender.com/en-us/business/)
7. ESET? {Champlain uses for AV, but seems like they also have patch mgmt} (https://help.eset.com/?segment=business&lang=en-US)
8. https://batchpatch.com/
9. Ivanti Security Controls (Specifically mentioned vCenter snapshot support!!)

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
