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

- Create two Virtual Machines. One Virtual Machine will be the Domain Controller.
- Disable Windows Firewall
- Set Windows 11 VM DNS settings to the Domain Controllers' private IP Address
- Use PowerShell for ping success

<h2>Deployment and Configuration Steps</h2>

<p>
<img width="425" height="611" alt="image" src="https://github.com/user-attachments/assets/9629b198-50bb-4405-9fee-0c42f68bf53b" />
</p>
<p>
I created two Virtual Machines, one for "Windows 11" and the other will transition into the "Domain Controller". The Windows 11 VM will join the Domain Controller VM and have access to its server. Both Virtual Machines have their own virtual NIC (Network Interface Card), but I set the DNS IP Address and the Windows 11 (NIC) to the same IP Address as the Domain Controller.  </p>
<br />

<p>
<img width="688" height="514" alt="image" src="https://github.com/user-attachments/assets/7ef2b4c6-6501-4125-8eb6-751b2cd6ae79" />

</p>
<p>
Log in to the Domain Controller Virtual Machine and disable the Windows Firewall. Copy its public IP Address and log into the Remote Desktop Protocol, search for "Windows Firewall" from the start menu to disable. Now, copy the Domain Controllers VM IP Address before going to Windows 11 VM network settings to access its NIC (Network Interface Card) to paste the Domain Controller private IP Address. </p>
<br />

<p>
<img width="831" height="249" alt="image" src="https://github.com/user-attachments/assets/55b62a51-a1b8-40bd-bfe5-197b26abe14e" />

</p>
<p>
Go back to the Virtual Machines and restart the Windows 11 VM. Now log into Windows 11 VM and attempt to ping the Domain Controller VM. We do this by copying the Domain Controllers VM's private IP Address. Open PowerShell by clicking the Start logo on Windows and typing "PowerShell" in the search bar. Once open, type "ping (Domain Controllers VM private IP Address)". Run "ipconfig /all" to make sure DNS settings show Domain Controller VM private IP Address.</p>
<br />
