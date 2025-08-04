<p align="center">
<img src="https://i.imgur.com/QVeeqkH.jpeg"alt="VPN" height="80%" width="80%"/>
</p>

<h1>Virtual Private Network (VPN) Configuration Tutorial</h1>
What's a VPN? An arrangement whereby a secure, apparently private network is achieved using encryption over a public network, typically the internet.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Proton VPN (free account) 

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>What's needed for the installation?</h2>

- Microsoft Azure account with an active subscription (free or paid) 
- An active resource group.
- A VM (virtual machine).
- An active RDP (remote desktop protocol).

<h2>Create Virtual Machine in Azure</h2>
For this tutorial, I will be using a VM I've already set up through my previous tutorials. 
<br/> 
<h5> Step 1: Browse to https://whatismyipaddress.com/ FROM WITHIN YOUR OWN MACHINE and take note of this in a text file </h5>

- In Azure, locate and create a resource group (using your free or paid subscription.
  
- Create a Windows 10 Virtual Machine in another geographic location (try a different country)

- Log into the VM with Remote Desktop

- Browse to https://whatismyipaddress.com/ and take note of this in a text file
  
<img src="https://i.imgur.com/GJh2qx4.png" height="80%" width="80%"/>

<p>

<h5> Step 2: (Sign up for ProtonVPN and test the VPN connection) </h5>

- On your actual computer, sign up for the free version of Proton VPN https://account.protonvpn.com/signup?plan=free&language=en  

- Back within your VM, download the Proton VPN client

<img src="https://i.imgur.com/hfD45kD.png" height="80%" width="80%"/>

- Log in to the VPN (https://account.protonvpn.com/login) and choose a VPN server in yet another country
  
<img src="https://i.imgur.com/NBJlf5r.png" height="80%" width="80%"/>
<img src="https://i.imgur.com/yltAGOe.png" height="80%" width="80%"/> 

- Browse to https://whatismyipaddress.com/  and take note of this in a text file
  
<img src="https://i.imgur.com/dkuagLZ.png" height="80%" width="80%"/>

- (Clean up Azure resources)
<h5 align="center">Ensure the resources/Resource Group have been deleted. This concludes the tutorial, and now we have insight into how to set up and configure a VPN!</h5>
	
</p>
