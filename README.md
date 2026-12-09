# Azure Microsoft Defender Endpoint

## Objective


This project involved building and investigating a simulated enterprise security environment using Microsoft Azure and Microsoft's security tools. The primary objective was to gain practical experience with identity and access management, endpoint security, threat detection, incident investigation, and security log analysis.

### Skills Learned


- Kusto Query Language (KQL)
- Azure Log Analytics
- Endpoint Detection and Response (EDR)
- Security Alert Investigation
- The Principle of Least Privilege
- Microsoft Entra ID
- Azure RBAC
- Identity and Access Management (IAM)

### Tools Used


- Microsoft Azure
- Microsoft Entra ID
- Azure Role-Based Access Control (RBAC)
- Windows Server 2022
- Microsoft Defender for Endpoint
- Microsoft Defender for Cloud
- PowerShell
- Remote Desktop Protocol (RDP)
- Microsoft Defender Live Response
- Azure Log Analytics
- Kusto Query Language (KQL)

## Steps


**1. Azure Identity and Acess Management**

Learned how to create, update, and delete user accounts and manage user permissions.
Created three users - screenshot
1. Ben Jordan - Development -Assign appropriate Azure built-in roles - Contributor
Diego Williams - HR - Assign appropriate Azure built-in roles - Reader
John Jones - Security Reader- Assign appropriate Azure built-in roles - Security Reader
2. contributer role can create and manage Azure resources
reader role can view assigned Azure resources
security reader role can view security-related configurations
3. Following least priviledge giving users only the minimum permissions they need to perform their assigned jobs. Developers can manage resources without receiving unnecessary permission to grant access to others. HR users can view resources without having permission to modify or delete them. Security users can monitor security information without unnecessary administrative privileges.
<img width="1179" height="819" alt="Full Screen #752" src="https://github.com/user-attachments/assets/b81e0c6b-85c5-47bd-9fed-f596afb94e96" />


**2. Azure Windows Server**

Deployed and configured a Windows Server virtual machine (Windowslabserver) in Microsoft Azure to support Microsoft Defender for Endpoint onboarding, security event monitoring, attack simulation, and incident investigation.

<img width="1160" height="811" alt="Full Screen #751" src="https://github.com/user-attachments/assets/519449c9-1474-434f-9f5a-ca681cc89cfc" />


**3. Kql Analysis**

In Azure ran kql to verify any unusual user activity. Establishing when the activity started and how it developed. Look for administrative operations that could indicate unexpected changes in Azure environment. I did not find any unusal activity but discoverd different patters such as successful login from an similair location. Authentication attempts during same time frame.
mgsrc<img width="1150" height="800" alt="Full Screen #769" src="https://github.com/user-attachments/assets/1122d4bc-a2dd-4d29-9827-d2b3dffc98d0" />


**4. Microsoft Defender for Endpoint**

Verified that Microsoft Defender for Endpoint was operational on the Windows Server virtual machine, Windowslabserver. This verification confirmed that the Windows Server was onboarded and ready to participate in the lab's endpoint security monitoring and SOC investigation activities.
<img width="1182" height="809" alt="Full Screen #770" src="https://github.com/user-attachments/assets/3954660d-6f73-4454-94e3-df1f4679bf13" />

**5. Microsoft Defender Live Response**

Accessed the Windows Server endpoint through Microsoft Defender for Endpoint. Established a remote Live Response session with Windowslabserver and and gained hands-on experience with Defender's remote endpoint investigation capabilities.

<img width="614" height="428" alt="Full Screen #772" src="https://github.com/user-attachments/assets/f80412c8-d54c-4038-bf15-614e85bda3d8" />

