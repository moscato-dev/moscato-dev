[active-directory.md](https://github.com/user-attachments/files/36873212/active-directory.md)
# Active Directory Homelab

![Alt Text](/images/diagram.png)
<h1>Contents</h1>

- Summary
- Overview
- Instructions

<h1>Summary</h1>

I watched [Josh Madakor's step-by-step guide](https://www.youtube.com/watch?v=MHsI8hJmggI) on how to set up a homelab running active directory. I took this opportunity to deepen my understanding of active directory by following along. This is my documentation of his instructions in a text format, which also includes some highlights of my personal experience in setting up this homelab project.
It was smooth sailing until I got a prompt stating the firewall was blocking routing and remote access. I explain that hiccup and how I fixed it later in this story.

<h1>Overview</h1>
<ol>
  <li>Download and Install ORACLE Virtualbox.</li>
  <li>Download Windows 10 and Windows Server 2019 ISOs.</li>
  <img src="/images/iso_download.png" alt="Alt Text">
  <li>Create a VM which will be the Domain Controller, which will host Active Directory.</li>
  <li>Give the VM two network adapters. One will be used to connect to the outside internet. The other will be used to connect to the VirtualBox private network (the network the clients will connect to).</li>
  <li>Install Windows Server 2019 on the VM.</li>
  <li>Assign IP addressing for the internal network. (The external network should automatically get IP addressing from your home network).</li>
  <li>Name the server, create active directory, and create the domain.</li>
  <li>Configure NAT and routing. (so the clients on the private network can reach the internet through the domain controller).</li>
  <li>Setting up a DHCP on the domain controller (so the client VM can automatically be assigned an IP address).</li>
  <li>Run a powershell script, creating over 1000 users.</li>
  <li>Create another VM which will be a client.</li>
  <li>Install Windows 10 on the VM.</li>
  <li>Connect it to the private VirtualBox network.</li>
  <li>Rename the client and join it to the domain.</li>
  <li>Log into the client with one of the domain accounts.</li>
</ol>

<h1>Instructions</h1>
