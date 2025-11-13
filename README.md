<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Create two Virtual Machines: one as the Domain Controller and the other running Windows 11 as a client system.
- Disable Windows Firewall
- Set Windows 11 VM DNS settings to the Domain Controllers' private IP Address
- Verify network communication using PowerShell

<h2>Deployment and Configuration Steps</h2>

<p>
<img width="425" height="611" alt="image" src="https://github.com/user-attachments/assets/9629b198-50bb-4405-9fee-0c42f68bf53b" />
</p>
<p>
I created two virtual machines—one running Windows 11 and the other designated as the Domain Controller. The Windows 11 VM was configured to join the domain managed by the Domain Controller and access its network resources. Each virtual machine has its own virtual NIC (Network Interface Card); however, the DNS IP address on the Windows 11 VM was set to the Domain Controller’s IP address to enable proper name resolution and domain communication.<br />

<p>
<img width="688" height="514" alt="image" src="https://github.com/user-attachments/assets/7ef2b4c6-6501-4125-8eb6-751b2cd6ae79" />

</p>
<p>
After setting up the virtual environment, I logged into the Domain Controller VM to configure essential network settings. I began by disabling the Windows Firewall to allow full communication between the domain and client machines. Using Remote Desktop Protocol (RDP), I connected to the Domain Controller via its public IP address and confirmed the firewall configuration through the Windows Defender Firewall settings. Once I verified the connection, I copied the Domain Controller’s private IP address and set it as the DNS server within the Windows 11 VM’s NIC (Network Interface Card) configuration.<br />

<p>
<img width="831" height="249" alt="image" src="https://github.com/user-attachments/assets/55b62a51-a1b8-40bd-bfe5-197b26abe14e" />

</p>
<p>
After configuring the network settings, I restarted the Windows 11 virtual machine to apply the changes. Once the system was back online, I logged into the Windows 11 VM and verified connectivity with the Domain Controller. Using the Domain Controller’s private IP address, I opened PowerShell from the Start menu and executed a ping command to confirm successful network communication between the two machines. To validate the configuration, I ran ipconfig /all and confirmed that the DNS server address correctly displayed the Domain Controller’s private IP.<br />
