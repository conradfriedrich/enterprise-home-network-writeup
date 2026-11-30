This is a work-in-progress writeup of a cyber security project which models a simple enterprise network consisting of a jumpbox, a windows and a linux workstation, an AD domain controller, security servers running SIEM, and a kali attack box.

The VMs are configured to be vulnerable, such that an attacker can break into the network, demonstrating Reconnaissance, initial foothold, lateral movement, privilege escalation, persistence and data exfiltration. 

The project is adapted from projectsecurity.io, with several customizations.

- [Setup VMs](setup-vms.md) 
- [Configure Vulnerable Environment](configure-vuln.md)       
- [Attack scenario](attack-detect.md)       
- [Detecting the attack]()       