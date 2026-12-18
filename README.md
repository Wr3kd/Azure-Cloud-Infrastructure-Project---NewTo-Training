# Azure-Cloud-Infrastructure-Project---NewTo-Training
<h1>The Briefs:</h1>
  
<h2>Infrastructure as a Service (IaaS)</h2>

Create an azure  Virtual Machine 

OS ( Windows Server 2016)

Install IIS role (Web Server)

Test the Webserver hosted on the VM using the browser (Make sure port (HTTP 80) and (RDP 3389) are enabled on the firewall)

[My Project](IaaS-Project.md)

<h2>Create a Virtual Network</h2>
Create a virual network for 2 sites

Use 10.0.0.0/16 and subnet it into 10.0.1.0/24 and 10.0.2.0/24

Use 10.0.1.0/24 for Site 1    10.0.2.0/24 for Site 2

Create 2 virtual machines and associate one of the machines to different subnets

Test the connection(Not recommended disable firewall when test) , alternatively you can allow icmp protocol  on the firware

[My Project](Virtual-Network.md)

<h2>Platform as a Service(PaaS)</h2>

Create a web app (choose any region)

Consider higher performance 

The web must be deployed using windows docker engine or latest microsoft Code 

Modify web page using Azure powershell builtin (modify wwwroot and edit the page)

Test the web page on the browser.

[My Project](PaaS.md)

<h2>Storage Accounts</h2>

Create Storage account – Container(Blobs and Files)

Upload files to your blob storage

Connect and test

Monitor Storage Account(Insights)

[My Project](Storage-accounts.md)

<h2>Azure SQL(Structured Query Language)</h2>

What is SQL?
  - A collection of integrated records
  It could be in a form of structured or unstructured data

  - Example: If you know how your data is arranged, then you can retrieve it

Create Azure SQL

Test the database

[My Project](Azure-SQL.md)

<h2>Implementing an Azure IoT Hub</h2>

Task 1: Create  an IoT Hub  

Task 2: Add an IoT Device

Task 3: Test the device using the Raspberry Pi Simulator Or Central IoT Application

  Download IoT plug and play app (Playstore or App store) to connect network device to IoT for management.
  
  AutoPi– Is a platform designed to connect your network devices or a car to the cloud. It collects data of your device and send it to the cloud. 
  For a car (Speed, Engine health , fuel effiency …and more)

[My Project](IoT-Hub.md)
<br>
