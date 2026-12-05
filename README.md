# My-first-azure-vm-deployment
Azure Cloud Infrastructure Deployment project where I deployed a simple web page on a Linux virtual machine in Microsoft Azure.
In this project I created the basic building blocks of a small cloud setup: a resource group to organize everything, a virtual machine to act as the server, a storage account for files, and a virtual network with firewall rules to control who can reach the server. I connected to the VM securely over SSH using a key file, installed the Nginx web server, and published my own HTML page that anyone can open from the VM's public IP address in a browser.

I also looked at access control (RBAC) to understand how permissions are given in Azure, and I deleted all the resources at the end to avoid extra cost.

The goal of this project was to learn how the main parts of a cloud deployment (compute, storage, networking and access permissions) work together, and to get hands-on practice with Azure and Linux.
