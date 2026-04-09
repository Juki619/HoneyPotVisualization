# Azure Honeypot with GeoIP Attack Mapping

## Overview
The goal of this project was to simulate a real-world attack scenario by deploying a deliberately vulnerable system in the cloud and observing how attackers interact with it.

To do this, I created a Windows virtual machine in Microsoft Azure, exposed it to the internet, and monitored failed login attempts. I then used Microsoft Sentinel to collect and analyze those logs and enriched the data with GeoIP information to visualize where attacks were coming from.

This project helped me understand how security teams detect, investigate, and visualize suspicious activity in a cloud environment.

---

## Technologies Used
- Microsoft Azure (VMs, Networking)
- Microsoft Sentinel (SIEM)
- Log Analytics Workspace
- Windows Event Logs
- KQL (Kusto Query Language)
- GeoIP dataset (CSV)

---

## Project Walkthrough (Step-by-Step with Purpose)

### 1. Setting Up the Environment
I started by creating a resource group and virtual network in Azure to organize and contain all the resources for this project.

Then, I deployed a Windows virtual machine. Azure automatically created supporting components like a public IP address, network interface, disk, and a Network Security Group (NSG), which acts as a firewall.

The goal here was to build a realistic cloud system that could be exposed to the internet and monitored.

---

### 2. Making the VM a Honeypot (Intentionally Vulnerable)
To attract potential attackers, I needed to make the system easy to access.

I modified the NSG to allow all inbound traffic, essentially removing network-level protection. Then, inside the VM, I disabled the Windows Defender Firewall to remove host-level protection as well.

The reason for doing this was to simulate a poorly secured system, which is a common real-world scenario attackers look for.

I verified that the VM was reachable by pinging it and connecting via RDP.

---

### 3. Generating and Identifying Attack Activity
Once the VM was exposed, I tested failed login attempts using incorrect credentials.

These failed logins are important because Windows logs them as Event ID 4625, which represents failed authentication attempts.

This is exactly the type of activity security analysts monitor for, since repeated failed logins can indicate brute-force attacks.

I confirmed these logs by navigating to:
Windows Logs → Security and filtering for Event ID 4625.

---

### 4. Sending Logs to a SIEM (Microsoft Sentinel)
Manually checking logs on a machine is not scalable, so I set up a Log Analytics Workspace to collect logs centrally.

Then, I connected the VM to Microsoft Sentinel and enabled the Windows Security Events connector using the Azure Monitoring Agent (AMA).

This step is important because SIEM tools like Sentinel allow security teams to monitor multiple systems in one place and detect patterns across large datasets.

---

### 5. Analyzing Logs with KQL
Inside Sentinel, I queried the logs using Kusto Query Language (KQL) to filter for failed login attempts:

```kql
SecurityEvent
| where EventID == 4625
