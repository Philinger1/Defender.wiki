[Plan your Microsoft Defender for Endpoint deployment | Microsoft Docs](https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/deployment-strategy?view=o365-worldwide)

 
Enroll Defender on not intune joinded Devices
 
For scoping the initial scope using the Pilot Mode, it is required to use the MDE device tag for limiting the scope. For enabling the management use the tag: MDE-Management for each device. After applying the devices is available for joining the new management process. When removing the Pilot Mode all devices will be automatically part of the new management service when supported.
 


 
Setup Role:
 
MEM
Visible in MEM and managed by MDE. Managed by MDE means the device is managed by Defender for Endpoint using the new configuration feature.
 
[Managing Microsoft Defender for Endpoint with the new Security Management feature in MEM (jeffreyappel.nl)](https://jeffreyappel.nl/managing-microsoft-defender-for-endpoint-with-the-new-security-management-feature-in-mem/)

With SCCM
Configure your tenant to support Microsoft Defender for Endpoint Security Configuration Management
1.	Sign in to [Microsoft 365 Defender portal](https://security.microsoft.com/) and go 
 
2.	Configure Pilot Mode and Configuration Manager authority settings to fit your organization needs:
 
[Manage Microsoft Defender for Endpoint configuration settings on devices with Microsoft Endpoint Manager | Microsoft Docs](https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/security-config-management?view=o365-worldwide)

Enroll Defender on intune joined Devices
E3 License

 
 



Alternative:
 
 


 

 

[How to Setup and Deploy Microsoft Endpoint Management and Defender for Endpoint | by Andre Camillo | Microsoft Azure | Medium](https://medium.com/microsoftazure/how-to-setup-and-deploy-microsoft-endpoint-management-and-defender-for-endpoint-182553640b80)
 

Create Azure AD Groups:
For the configuration rules use the property systemLabels part of the AzureAD device object. Below values are available:
•	MDEJoined – Devices that are joined the directory
•	MDEManaged – Devices that are actively using the security management for Microsoft Defender for Endpoint
 
 
Defender for Endpoint:
1.	EDR = Endpont Detection and Response > threat -Detection
•	[Verwalten von Incidents - Learn | Microsoft Docs](https://docs.microsoft.com/de-de/learn/modules/mitigate-incidents-microsoft-365-defender/3-manage-incidents)
2.	MDVM=Threat & Vulnerability Management 
•	Procatic remediationa of micconfigurations agentless, cloud-powered capabilities that provide continuous, real-time, risk-based vulnerability management. > Risc-Detection
3.	NGP= Next Generation Protection: Microsoft Defender Antivirus 
4.	ASR=Attack Surface Reduction > reduce Attack Surface (Angriffsfläche)
•	Untrusted Websites
•	Applocker (trust onl Intune,Store, SCCM Apps)
•	Protected Folders (only specified Apps have Access) > Ransomware
•	Network Protection (SmartScreen)
i.	Pishi, Malware, untrusted, explots – send signals Security Center
•	Exploit - Protection
•	And mayn Attaack Surface Reduction Rules (E.g. Block Office App creating executables, or building Child Process (= Macros)
•	Device Control (USB,…)
•	Audit
•	AIR= Automated Investigation and Response  (P2)
o	Alert > Automated investigation and Remdiation begins (KI basiert)
o	Notprotecteed, Any remediation (Approval), NON-tempFolders, CoreFolders,  Full (all)
•	MS Thread Experts P2
o	More Details of a Trhead (Scope, Advanced Hunting Query…)
•	Device Discovery P2
•	Device Inventory P2
•	Support or Windows Ser and non-Windows) P2
[Compare Microsoft endpoint security plans | Microsoft Docs](https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/defender-endpoint-plan-1-2?view=o365-worldwide)

Defender für Server:
[Übersicht über Microsoft Defender für Server | Microsoft Docs](https://docs.microsoft.com/de-de/azure/defender-for-cloud/defender-for-servers-introduction)

SETUP

1.	Lizenzenz
2.	Netzwerk
o	Proxy Telemetrydaten auf jeden Fall schiekn auch wenn Internet geperrt: 
[Einrichten Microsoft Defender für Endpunkt Bereitstellung | Microsoft Docs](https://docs.microsoft.com/de-de/microsoft-365/security/defender-endpoint/production-deployment?view=o365-worldwide)
3.	Oboarding


[Evaluierungslabor für Microsoft Defender für Endpunkt | Microsoft Docs](https://docs.microsoft.com/de-de/microsoft-365/security/defender-endpoint/evaluation-lab?view=o365-worldwide)
[Microsoft Defender for Endpoint evaluation lab - My personal experience | LinkedIn](https://www.linkedin.com/pulse/microsoft-defender-endpoint-evaluation-lab-my-sevegnani/?trackingId=ALPrqaNWTmy7gL%2FiT0BQtw%3D%3D)


Bei Verwendung eines a3rd party Antivrus Programmes:
 
[Endpunkterkennung und -reaktion im Blockmodus | Microsoft Docs](https://docs.microsoft.com/de-de/microsoft-365/security/defender-endpoint/edr-in-block-mode?view=o365-worldwide)

[Häufige Fehler, die beim Festlegen von Ausschlüssen vermieden werden sollten | Microsoft Docs](https://docs.microsoft.com/de-de/microsoft-365/security/defender-endpoint/common-exclusion-mistakes-microsoft-defender-antivirus?view=o365-worldwide)

[MDE Antivirus Configuration Common Mistakes and Best Practice - Microsoft Tech Community](https://techcommunity.microsoft.com/t5/core-infrastructure-and-security/mde-antivirus-configuration-common-mistakes-and-best-practice/ba-p/2127405)

https://docs.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-antivirus/configure-server-exclusions-microsoft-defender-antivirus
Antivirus Policy:
[Defender-Konfigurationsdienstanbieter - Windows Client Management | Microsoft Docs](https://docs.microsoft.com/de-de/windows/client-management/mdm/Defender-csp?WT.mc_id=Portal-fx)

Find Polcies:
Powershell on the Client
$x =Get-MpPreference
$x.ExclusionExtension
$x.ExclusionPath 

Or Regedit:
Computer\HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Policies\Microsoft\Windows Defender\Policy Manager

Or Event Viewer:
Applications And Services logs/Microsoft/Windows/Windows Defender/Operational,



TroubleShooting mode
In Atnivirus policy:
 
	Tamper 
Bitlocker:
[Best Practices for Deploying BitLocker with Intune | Petri IT Knowledgebase](https://petri.com/best-practices-for-deploying-bitlocker-with-intune/)


FireWall:
https://docs.microsoft.com/en-us/mem/intune/protect/endpoint-security-firewall-rule-tool
[Manage Windows Defender Firewall settings with Endpoint security: Move from Group Policy to Microsoft Intune – imab.dk](https://www.imab.dk/manage-windows-defender-firewall-settings-with-endpoint-security-move-from-group-policy-to-microsoft-intune/)

ASR:
AUDIT or WARN
[Verwenden von Regeln zur Verringerung der Angriffsfläche, um eine Infektion durch Schadsoftware zu verhindern | Microsoft Docs](https://docs.microsoft.com/de-de/microsoft-365/security/defender-endpoint/attack-surface-reduction?WT.mc_id=Portal-fx&view=o365-worldwide)


Evaluation Lab Docu
[(5) Microsoft Defender for Endpoint evaluation lab - My personal experience | LinkedIn](https://www.linkedin.com/pulse/microsoft-defender-endpoint-evaluation-lab-my-sevegnani/?trackingId=rhtb8Va9TwKpz6q8%2BGzMig%3D%3D)

Docu to enable Defender
[Enable Microsoft Defender for Endpoint in Intune (cloudtekspace.com)](https://www.cloudtekspace.com/post/onboard-windows-devices-to-mde-using-intune)

Device Control:
[Enable Microsoft Defender for Endpoint in Intune (cloudtekspace.com)](https://www.cloudtekspace.com/post/onboard-windows-devices-to-mde-using-intune)


Anvance Threat hunting
[Microsoft 365 Defender – Advanced Threat Hunting Basics – Shehan Perera:[techBlog]](https://shehanperera.com/2022/07/17/defender-threat-hunting-1/)
