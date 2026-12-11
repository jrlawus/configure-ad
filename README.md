<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Enabling and Unlocking Accounts and Resetting Passwords (Azure)</h1>
This tutorial outlines the implementation of enabling & unlocking accounts and resetting passwords in Active Directory within Azure Virtual Machines.<br />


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

<p>Dealing with Account Lockouts
<p>Get logged into dc-1
<p>Pick a random user account you created previously
<p>Attempt to log in with it 10 times with a bad password

<p>Configure Group Policy to Lockout the account after 5 attempts:
How To Configure Account Lockout Threshold in Group Policy

<p>Attempt to log in with it 6 times with a bad password

<p>Observe that the account has been locked out within Active Directory
<p>Unlock the account
<p>Reset the password
<p>Attempt to login with it

<p>Enabling and Disabling Accounts
<p>Disable the same account in Active Directory
<p>Attempt to login with it, observe the error message
<p>Re-enable the account and attempt to login with it.

<p>Observing Logs
<p>Observe the logs in the Domain Controller
<p>Observe the logs on the client Machine
