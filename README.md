<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How to Deploy on-premises Active Directory within Azure Compute](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 11 (25H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Step 1
- Step 2
- Step 3
- Step 4

<h2>Deployment and Configuration Steps</h2>

<p>
<p>Setup Domain Controller & Client-1 in Azure
<p>Domain Controller Setup
<p>Create a Resource Group
<p>Create a Virtual Network and Subnet
<p>Create the Domain Controller VM (Windows Server 2022) named “DC-1”
<p>Fill in user credentials
<p>After VM is created, set Domain Controller’s NIC Private IP address to be static
<p>Log into the VM and disable the Windows Firewall (for testing connectivity)

<p>Client-1 Setup
<p>Create the Client VM (Windows 10) named “Client-1”
<p>Fill in user's credentials
<p>Attach it to the same region and Virtual Network as DC-1
<p>After VM is created, set Client-1’s DNS settings to DC-1’s Private IP address
<p>From the Azure Portal, restart Client-1
<p>Login to Client-1
<p>Attempt to ping DC-1’s private IP address
<p>Ensure the ping succeeded
<p>From Client-1, open PowerShell and run ipconfig /all
<p>The output for the DNS settings should show DC-1’s private IP Address

</p>
<br />

<p>Install Active Directory
<p>Login to DC-1 and install Active Directory Domain Services
<p>Promote as a DC: Setup a new forest as mydomain.com (can be anything, just remember what it is)
<p>Restart and then log back into DC-1 as user: mydomain.com\labuser

<p>Create a Domain Admin user within the domain
—
<p>In Active Directory Users and Computers (ADUC), create an Organizational Unit (OU) called “_EMPLOYEES”
<p>Create a new OU named “_ADMINS”
<p>Create a new employee named “Jane Doe” (same password) with the username of “jane_admin” / Cyberlab123!
<p>Add jane_admin to the “Domain Admins” Security Group
<p>Log out / close the connection to DC-1 and log back in as “mydomain.com\jane_admin”
<p>User jane_admin as your admin account from now on


<p>Join Client-1 to your domain (mydomain.com)
—
<p>From the Azure Portal, set Client-1’s DNS settings to the DC’s Private IP address (Already done)
<p>From the Azure Portal, restart Client-1 (Already done)
<p>Login to Client-1 as the original local admin (labuser) and join it to the domain (computer will restart)
<p>Login to the Domain Controller and verify Client-1 shows up in ADUC
<p>Create a new OU named “_CLIENTS” and drag Client-1 into there

</p>
<br />

<p>
<p>Setup Remote Desktop for non-admin users on Client-1
<p>Log into Client-1 as mydomain.com\jane_admin
<p>Open system properties
<p>Click “Remote Desktop”
<p>Allow “domain users” access to remote desktop
<p>You can now log into Client-1 as a normal, non-administrative user now
<p>Normally you’d want to do this with Group Policy that allows you to change MANY systems at once (maybe a future lab)


<p>Create a bunch of additional users and attempt to log into client-1 with one of the users
—
<p>Login to DC-1 as jane_admin
<p>Open PowerShell_ise as an administrator
<p>Create a new File and paste the contents of the script into it
<p>Run the script and observe the accounts being created
<p>When finished, open ADUC and observe the accounts in the appropriate OU　(_EMPLOYEES)
attempt to log into Client-1 with one of the accounts (take note of the password in the script)
</p>
<br />
