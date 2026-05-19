## Introduction to Meraki Cloud Management with IOS XE (Configuration Source:Device)

Cloud management with device configuration represents a significant evolution of Cloud Monitoring for Catalyst, which has enabled users to integrate their C9000 series switches into the Meraki dashboard to view switch statistics, configuration details and troubleshooting tools. Building on this foundation, cloud-managed IOS XE switches with device configuration allow the choice to access to the Cloud CLI from dashboard, empowering users to leverage the benefits of cloud management, while maintaining access to all of the capabilities of the underlying IOS XE firmware.

## What's New?

- Configuration Source:Device is the evolution of Cloud Monitoring for Catalyst
- Dashboard-based onboarding experience (no application required)<br>
    Learn more about this onboarding experience [here](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Onboarding_Cloud-Managed_Catalyst_switches_to_the_Meraki_Dashboard)
- Significant cloud connectivity benefits over Cloud Monitoring
- Write-capable Cloud CLI, to modify switch configuration directly from dashboard, with session and change logging.<br>
    [Learn more about Clouc CLI](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Cloud_CLI_for_cloud-native_IOS_XE)
- Intelligent packet capture
- Alert hub integration
- Syslog event logging
  
## Configuration Source:Device Mode Pre-checks

We have 5 steps that we need to follow to prepare us for onboarding.

Step 1: Confirm that the switch meets the minimum hardware and software requirements.

- Hardware: Catalyst 9200, 9300, 9500 switches ([full list of supported switches](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Hybrid_Operating_Mode_for_Catalyst_Cloud-Managed_Switches_-_Overview))
- Software: IOS-XE 17.15.3

Step 2: Verify access to the Meraki dashboard.
([https://dashboard.meraki.com](https://dashboard.meraki.com))

Step 3: Ensure reachability.
![](./assets/image2.png)

Step 4: Determine the dashboard network(s) for Hybrid Operation Mode.

Add the Configuration Source:Device switches to an existing or new dashboard network.<br>
Networks must be the "switch" or "combined" type.

Complete information about configuration prerequisites can be found
[link](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Connect_Hybrid_Operating_Mode_Catalyst_Switch_to_Dashboard?mt-draft=true).

!!! note 
    For lab purposes, we have ensured that the switch met the needed for onnectivity to the cloud.

##Cloud Management with IOS XE (Configuration Source:Device) Onboarding

### Loging to Meraki Dashboard

Access the Meraki Dashboard on the following link using the provided credentials in the overview section.
[https://dashboard.meraki.com](https://dashboard.meraki.com)


Please choose the ***"Sign in to personal account"*** option.

![](./assets/image3.png)

### Create a new Network

Click on the Network bar.<br>
A drop-down menu will appear and select the
option to create a network.

![](./assets/image4.png){ width="600" }

Create the network with the following parameters (in the screenshot
below we have used pod number 1 as an example).

![](./assets/image5.png){ width="600" }

Click in "Create Network"

### Configuring the switch 

Open Putty and connect to <span style="color:red"><strong>198.18.129.151</strong></span>

Please use the following credentials to connect to device:<br>
**username: CiscoLive<br>**
**password: CiscoLive<br>**


#### Service Meraki Connect

To begin, the switch-side service in IOS XE must be enabled to initiate
communication with the cloud.

While in configuration mode on the switch, enter service meraki connect<br>
```ios
PODX#conf t
PODX(config)#service meraki connect
```

In the switch we should be seeing the following logs <br>
```ios
%MERAKI-5-DEVICE_HAS_BEEN_REGISTERED: Switch 1 has been registered
%IOSXE_INFRA-6-MERAKI_TUN_IF_INFO: Launched Meraki Mgr daemon.
%LINEPROTO-5-UPDOWN: Line protocol on Interface TLS-VIF2, changed state to up
%MERAKI_MGRD-5-PRI_TUNNEL_STATE: Switch 1 R0/0: meraki_mgrd: Primary Tunnel State: state changed from DOWN to UP
%MERAKI_MGRD-5-SEC_TUNNEL_STATE: Switch 1 R0/0: meraki_mgrd: Secondary Tunnel State: state changed from DOWN to UP
```

### Check the tunnel status

To confirm the Catalyst 9000 switch has successfully registered and the Meraki Tunnel is connected, use the **show meraki connect command**.

The tunnel state should be Up.

The output will provide the required Cloud ID to claim the switch to a Dashboard network<br>
For example, the output of a successful connection may appear similar<br>
```ios
PODX#sh meraki connect 
Service meraki connect: enable
Meraki Tunnel Config
------------------------------------
  Fetch State:                Config fetch succeeded
  Fetch Fail:                 
  Last Fetch(UTC):            2025-05-27 00:36:57
  Next Fetch(UTC):            2025-05-27 01:38:54
  Config Server:              cs1-2037.meraki.com
  Primary:                    usw.nt.meraki.com
  Secondary:                  use.nt.meraki.com
  Client IPv6 Addr:           FD0A:9B09:1F7:1:7218:A7FF:FE23:2F80
  Network Name:               meraki admin network - wireless

Meraki Tunnel State
------------------------------------
  Primary:                    Up
  Secondary:                  Up
  Primary Last Change(UTC):   2025-05-27 00:37:02
  Secondary Last Change(UTC): 2025-05-27 00:37:02
  Client Last Restart(UTC):   2025-05-27 00:36:57

<truncated>

Meraki Device Registration
------------------------------------
  url:                        https://catalyst.meraki.com/nodes/register
  Device Number:              1
  PID:                        C9300-24UX
  Serial Number:              FCW2245G0K8
  Cloud ID:                   Q5TD-Z9Z6-VUAD <<<<<<<<<<<<<<<<<<<<<<<<<<<<<< Copy the Cloud ID of your output to claim the device in inventory
  Mac Address:                70:18:A7:23:2F:80
  Status:                     Registered
  Timestamp(UTC):             2025-05-27 00:35:58

```

### Adding the switch to Meraki Dashboard

#### Claim Devices

Navigate to ***Organization > Inventory***.<br>
Click in **+Claim Devices**<br>
![](./assets/image6.png)

Click Claim Individual Devices.<br>
![](./assets/image7.png)<br>

!!! note
    You can enter one or more Cloud IDs from your Catalyst switches. 

![](./assets/image8.png)<br>


#### Add the device to the network

After claiming the devices, on the Inventory page, select the checkbox next to the switches and then click in Add to Network

![](./assets/image9.png)<br>
In the Add devices to network window, choose the Dashboard Network for your switch and click Next.

![](./assets/image10.png)

Select Hybrid operating mode and enter level 15 privilege credentials for the switch<br>
!!! note
    In this case you are going to use the <br>
    Username:CiscoLive<br>
    Password:CiscoLive<br>
    Enable:  CiscoLive<br>

![](./assets/image111.png)<br>
Click in ***Next*** and finally in ***Add to network***

![](./assets/image12.png)


#### Verify Switch is claim and added to the Network

You can now go to ***Switching > Switches*** to confirm the switch is added to the network.

!!! note
    Please be sure that you select the ***"View new version"*** option in the switch page , this is located in the top right corner of the page.
    
Refreshning the page you are going to see dashboard mentioning that the onboarding process is in progress

![](./assets/processonb.png){ width="400" }

!!! info
    The Dashboard will start reporting data correctly within 5 to 8 minutes. It needs to push  configuration to the switch in order to retrieve data from it.

![](./assets/image13.png)

Now you can enjoy all the features that Meraki Dashboard provides for Hybrid Operating Mode

## Meraki Configuration Source:Device Mode Features 

### Cloud CLI

The Cloud CLI is a fully interactive CLI terminal hosted right in the
Meraki dashboard for your cloud-native IOS XE Catalyst switches and
wireless controllers.<br>
When launching the cloud CLI terminal, dashboard
will initiate a secure direct terminal session inside the Meraki Tunnel
to your Catalyst device. Once connected, you will have the same terminal
CLI experience you would have if you were to open your own direct VTY
session.

We can access the Cloud Cli through ***Switching > Switch > Cloud CLI tab***

In order to be able to configure the switches directly from dashboard , we will need to change the settings
Please click in ***Organization settings***

![](./assets/cloudcli1.png)

Change the seeting to ***Configuration access***

![](./assets/cloudcli2.png)

Click Save at the end of the page

Lets go back to ***Switching > Switch > Cloud CLI tab*** and click in ***"Launch Terminal"***

Once you Launch the Terminal Dashboard will ask you to enter your **Dashboard** Password in this case we need to use ***"CiscoLive2026"***

![](./assets/cloucli3.png)

From here you can configure the switch without the needed to be in a network that reaches the switch to SSH to it.

![](./assets/image22.png)

Once you close the Terminal under the Session History you will be able to get the information related to that session.<br>
It specifies if the user , type of sessions , session log and the config performed if it was a configuration type session<br>

![](./assets/image23.png)

Please check the [Cloud CLITerminal](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Cloud_CLI_for_cloud-native_IOS_XE) documentation for more information

### Config history Tool

From ***Switching > Switches > Switch*** page click on "config history" tab

![](./assets/image27.png)

!!! note
    NOTE: this feature will take around 5 minutes to be available after the onboarding as tool need to get the show run from the device.

On this menu Meraki Dashboard presents two different configuration versions, the running configuration and previous configuration versions automatically created after a change.

![](./assets/image28.png)

Links to copy on clipboard or download the full configuration are available for each window.


###  Packet Captures with Intelligent Capture 

From the Meraki Dashboard page click on a port to select it

![](./assets/image14.png)

Under the Troubleshooting section you can see the Packet Capture<br>
Click on "Packet Capture"

![](./assets/image15.png)

The page will redirect to the Intelligent Capture tool

!!! note
    Alternatively, you can open the capture page from ***Network-wide >Intelligent Capture***

Note the different field options have been populated according to the switch and port previously selected.

![](./assets/image16.png)

From here you can select between multiple options

You can either take a capture in one port or multiple ports

![](./assets/image17.png)

We can use filters to capture specific traffic

![](./assets/image18.png)

Before starting the capture you can decide between three options of how
to obtain the capture

![](./assets/image19.png)

Click in ***Start Capture***

With the Quick View Output Option, you can see the capture directly in
dashboard and we can filter traffic with dashboard filters directly in
Dashboard

![](./assets/image20.png)

We also have the option to Save the Capture in the Cloud or Download the
capture to your computer<br>
Please check the [Packet Capture
Documentation](https://documentation.meraki.com/General_Administration/Cross-Platform_Content/Packet_Capture_Overview#Intelligent_Capture)
for further information.


### Cycle a switch's port from Dashboard

From Meraki Dashboard page click on a port to select it, the following options will be displayed

![](./assets/image24.png)

Under the Troubleshooting section click on the icon next to "Disable and re-enable this port" This will be equivalent to "shut" "no shut" the switch's interface.

![](./assets/image25.png)

We can do the same for multiple ports under the "Tools" tab

![](./assets/image26.png)

### Event Log

We can see from the dashboard the logs of the switch , this is basically the show log from the switch

![](./assets/image29.png)

### Using Tags to identify interfaces 

From the Meraki Dashboard page go to Switch \> Switch ports.

![](./assets/image30.png)

From the switch ports page, you can add a tag to the Access Ports identifying them to a corresponding service or use, try typing "Sales" and hit enter to save the tag.

![](./assets/image31.png)

After the tags are created and assigned, they can be used on the search bar for ease finding.

![](./assets/image32.png)

### Cloud Monitoring Upgrades

!!! info
    The intention of this section is informative only; Hybrid Operation
    is supported only in the latest IOSXE version hence there is no image
    available to upgrade

Lab is currently running the latest version supported in Meraki Catalyst
Cloud Monitoring

Hybrid Operation for Catalyst allows upgrading the version of IOS XE on a monitored Catalyst switch using a simple centralized interface in Dashboard.

Performing IOS XE upgrades

A new section is available for Cloud Monitored devices. Within ***Organization > Firmware Upgrades***, the Schedule Upgrades tab contains a
section for Cloud Monitored.

![](./assets/image33.png)

![](./assets/image34.png)

Within the Cloud Monitoring section, select one or more switches toupgrade.

![](./assets/image35.png)

Click Schedule Upgrade and confirm the desired target version for eachswitch.

![](./assets/image36.png)

Select if you would like to perform the upgrade now or schedule a futuretime. Note that all time selections are in the time zone assigned to thenetwork in Dashboard.

![](./assets/image37.png)

![](./assets/image38.png)

After confirming, the status can be viewed in the status column.<br>
Upgrades can be canceled before starting but not while in progress.

For upgrades initiated using "upgrade now", there is a five-minute delay to permit cancellation before the process begins.

![](./assets/image39.png)

### Switching Monitoring and Application Visibility 

!!! note
    As this is a new network there is not going to be information of traffic analytics but we wanted to show how cool the feature is :)

From the left-hand menu in Dashboard click on "Network-wide" Then below
Monitor session click on "clients"

![](./assets/image40.png)

Dashboard will redirect to the client's page, here the applications
being used as well as alerts for all different switches on the selected
network are displayed.

![](./assets/image41.png)

You can choose the option to enable to enable traffic analysis as Detail
under ***Network-Wide > General***

![](./assets/image42.png)

This will enable the Traffic Analytics Option in the Dashboard

![](./assets/image43.png)

Here we can see the traffic being used in the network

![](./assets/image44.png)

If we click in one of the flows, it will show the clients that are using
that specific traffic

![](./assets/image45.png)

### Assurance

You can check them under ***Assurance > Alerts***

From here we can review alerts for the Switches , clients that can help
us to identify issues in the network

![](./assets/image46.png)

From here you can configure to receive alerts by email

![](./assets/image47.png)

***Note: All the features showed in section 3 are also available for Configuration Source:Cloud***

## Removing the device from Meraki Cloud Management configuration Source:Device

It is required to remove the switch from Hybrid Mode to migrate it to
Native IOSXE Changing from one service to another will be supported in
future releases.

Go to ***Switching > Switches***

![](./assets/image48.png)

The following page displays a list of all switches in the network,
select the Switch and then click remove

![](./assets/image49.png)

Click "Remove" on the following confirmation message

![](./assets/image50.png)

This action will push an Embedded Event Manager (EEM) script to the
switch to remove all the configuration of cloud monitoring.

??? tip "Congratulations"
    **You have finished the Catalyst Hybrid Operadion part.**

# Introduction to Meraki Cloud Management with IOS XE (Configuration Source:Cloud)

With the release of IOS XE 17.15, we are beginning an exciting
transition from a container-based architecture to one based on native
IOS XE with support for Meraki cloud management.

Cloud Operating Mode is the new version for fully cloud-managed Catalyst
switches, adding Cloud CLI and native IOS XE to the previous generation
of cloud management. 

In cloud operating mode, configurations are managed via the dashboard
and delivered entirely from the cloud.

This capability also offers a read-only Cloud CLI terminal you can use
to view the entire running-configuration or perform advanced
troubleshooting using IOS XE show commands. Learn more about this mode
and its supported switch
models [here](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Cloud-Native_IOS_XE_Overview).


## Cloud Operating Mode Pre-checks

We have 5 steps that we need to follow to prepare us for onboarding.

Step 1: Confirm that the switch meets the minimum hardware and software
requirements.

- Hardware: Catalyst 9200, 9300 switches ([full list of supported
  switches](https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Migration_from_CLI-managed_Catalyst_Switches_to_Meraki-managed_Mode))

- Software: IOS-XE 17.15.3

Step 2: Verify access to the Meraki dashboard.
([https://dashboard.meraki.com](https://dashboard.meraki.com))

Step 3: Ensure reachability.

![](./assets/image2.png)

Step 4: Determine the dashboard network(s) for Cloud Operation Mode

Add the cloud monitoring switches to an existing or new dashboard
network.

Networks must be the \"switch\" or \"combined\" type.

Complete information about configuration prerequisites can be found
[(https://documentation.meraki.com/MS/Cloud-Native_IOS_XE/Migration_from_CLI-managed_Catalyst_Switches_to_Meraki-managed_Mode).

For lab purposes, we have ensured that the switch met the needed connectivity to the cloud.

Overall process of the onboarding

![](./assets/image51.png)

## What's New? 

### Additional Features in 17.18.3

| Feature | Supported Models/Family | Minimum Required License |
| --- | --- | --- |
| `SmartPort Automation (early access - coming soon)` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `UAC Uplink Allow List (early access)` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Live Tool - Multicast` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Virtual Routing and Forwarding (VRF)` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `VRRP` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Configure Allowed VLAN DB on LSP` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Cloud EVPN Fabric` | C9300X and C9500H | Advanced |
| `Border Gateway Protocol (BGP)` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Routed Ports` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `In-Service Software Upgrade (ISSU)` | C9500H | Enterprise |
| `StackWise Virtual` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Rapid Per-VLAN STP (RPVST+)` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Uplink Auto-Configuration (UAC) Enhancements` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Sticky MAC allow list` | MS390 / C9200 / C9300 / C9500H | Enterprise |
| `Cloud EVPN Fabric enhancements: EVPN Multihoming and Catalyst 9500H support` | C9300X and C9500H | Advanced |

Key UAC improvements in 17.18.3:

- Gateway ARP probes replace ping probes for connectivity checks.
- Automatic fallback returns to the preferred uplink after a successful gateway ARP probe.
- Reboot logic now prioritizes the user-defined preferred uplink.
- Preferred and candidate uplink next-hops can be configured independently.
- Improved next-hop selection and interface scoring for management connectivity.

Cloud EVPN Fabric enhancements:

- EVPN Multihoming.
- Catalyst 9500 high-performance switch support.





## Onboarding the switch to Cloud Operation Mode 


!!! note 
    First part of onboarding is the same as Hybrid Operation Mode if you complete the onboarding of Hybrid you can move to section 6.3.2

### Configuring the Switch  

Open Putty application available at your workstation

```ios
\~ % ssh CiscoLive@198.18.129.151
(CiscoLive@198.18.5.2) Password:
PODX#
```


If asked for login credentials use the following<br>
username: CiscoLive<br>
password: CiscoLive<br>

### Service Meraki Connect

To begin, the switch-side service in IOS XE must be enabled to initiate
communication with the cloud.

While in configuration mode on the switch, enter service meraki connect.


```ios
PODX#conf t
PODX(config)#service meraki connect
```

In the switch we should be seeing the following logs

```ios
%MERAKI-5-DEVICE_HAS_BEEN_REGISTERED: Switch 1 has been registered
%IOSXE_INFRA-6-MERAKI_TUN_IF_INFO: Launched Meraki Mgr daemon.
%LINEPROTO-5-UPDOWN: Line protocol on Interface TLS-VIF2, changed state to up
%MERAKI_MGRD-5-PRI_TUNNEL_STATE: Switch 1 R0/0: meraki_mgrd: Primary Tunnel State: state changed from DOWN to UP
%MERAKI_MGRD-5-SEC_TUNNEL_STATE: Switch 1 R0/0: meraki_mgrd: Secondary Tunnel State: state changed from DOWN to UP
```



### Check the tunnel status

To confirm the Catalyst 9000 switch has successfully registered and the
Meraki Tunnel is connected, use the show meraki connect command.

The tunnel state should be Up.

The output will provide the required Cloud ID to claim the switch to a
Dashboard network.

For example, the output of a successful connection may appear similar
to:

```ios
PODX#sh meraki connect 
Service meraki connect: enable
Meraki Tunnel Config
------------------------------------
  Fetch State:                Config fetch succeeded
  Fetch Fail:                 
  Last Fetch(UTC):            2025-05-27 00:36:57
  Next Fetch(UTC):            2025-05-27 01:38:54
  Config Server:              cs1-2037.meraki.com
  Primary:                    usw.nt.meraki.com
  Secondary:                  use.nt.meraki.com
  Client IPv6 Addr:           FD0A:9B09:1F7:1:7218:A7FF:FE23:2F80
  Network Name:               meraki admin network - wireless

Meraki Tunnel State
------------------------------------
  Primary:                    Up
  Secondary:                  Up
  Primary Last Change(UTC):   2025-05-27 00:37:02
  Secondary Last Change(UTC): 2025-05-27 00:37:02
  Client Last Restart(UTC):   2025-05-27 00:36:57

<truncated>

Meraki Device Registration
------------------------------------
  url:                        https://catalyst.meraki.com/nodes/register
  Device Number:              1
  PID:                        C9300-24UX
  Serial Number:              FCW2245G0K8
  Cloud ID:                   Q5TD-Z9Z6-VUAD
  Mac Address:                70:18:A7:23:2F:80
  Status:                     Registered
  Timestamp(UTC):             2025-05-27 00:35:58

```

Switch will show meraki admin network-wireless because it has not been
assigned to any network , once it's being assigned the network name
under the show meraki connect will be the same as the one in dashboard

### Adding the switch to Meraki Dashboard

#### Claim Devices

Navigate to ***Organization > Inventory.***
Click in +Claim Devices <br>
![](./assets/image6.png)

Click Claim Individual Devices.<br>
![](./assets/image7.png)

![](./assets/image8.png)<br>
Note: You can enter one or more Cloud IDs from your Catalyst switches. 


#### Add the device to the network

After claiming the devices, on the Inventory page, select the checkbox next to the switches and then click in Add to Network

![](./assets/image9.png)

In the Add devices to network window, choose the Dashboard Network for
your switch and click Next.

![](./assets/image10.png)

Choose Cloud Operating Mode

![](./assets/image522.png)

Click ***Next > Add to Network***

After a couple of minutes the switch will reload , in the switch the
following log is seen

```ios
May 31 07:27:19.433: %MERAKI_MGRD-5-PRI_TUNNEL_STATE: Switch 1 R0/0:
meraki_mgrd: Primary Tunnel State: state changed from DOWN to UP
May 31 07:27:19.433: %MERAKI_MGRD-5-SEC_TUNNEL_STATE: Switch 1 R0/0:
meraki_mgrd: Secondary Tunnel State: state changed from DOWN to UP

Chassis 1 reloading, reason - Migrating to Meraki Managed mode
```

#### Verify Switch is Claim and added to the Network

If you are connected by console you are going to be able to see the
following logs indicating that the switch was able to boot in Meraki
mode correctly

```ios
Booting in Meraki mode

Switch                 Serial                                               Migration
Num    PID             Number             Cloud ID        Mac Address       Status       Mode
-----------------------------------------------------------------------------------------------
1   C9300-24UX         FCW2245G0K8        Q5TD-Z9Z6-VUAD  7018.a723.2f80    Registered   C9K-M

Please go to dashboard.meraki.com to manage above device(s).
You can locate the device(s) on the Meraki Dashboard using the Cloud ID(s).

Starting Meraki app...

service meraki connect is enabled.

Meraki app is up and connecting to Dashboard ...
Local status page is available ...
```

#### Verify Switch is added to the Network

You can now go to ***Switching > Switches*** to confirm the switch is added to the network.

![](./assets/image53.png)

Now the catalyst switch is again visible using Meraki Cloud Operation Mode

![](./assets/image54.png)

## Configuration Examples:

### Creating VLANs and Virtual Interfaces

Now that the Catalyst switch is onboarded for Cloud management, We can
make configuration changes, Let\'s configure some VLANs and virtual
interfaces in the switch

Click on ***Switching > Configure > Routing & DHCP***

![](./assets/image55.png)

The following page is displayed click on "create interface"

![](./assets/image56.png)

First we need to create Vlan1 interface to ensure reachability to the Dashboard
Create interface VLAN 1 with the following values , ensure to enable the ***"Preferred uplink"***

Based on your POD# please assign the following ip

POD1 - 10.10.10.250<br>
POD2 - 10.10.10.251<br>
POD3 - 10.10.10.252<br>
POD4 - 10.10.10.253<br>
POD5 - 10.10.10.254<br>

![](./assets/vlan1.png)

Create interface VLAN 100 with the following values

![](./assets/image57.png)


Click on "Add" to add more interfaces

Create VLAN 200 , VLAN 300 and VLAN 500 with the following settings

  ----------------- ----------------------------- -----------------------
    Name Vlan200            Name Vlan300            Name Vlan500  
    Subnet 198.18.6.0/24    Subnet 198.18.8.0/24    Subnet 198.18.5.0/24
    Interface IP             Interface IP             Interface IP 
    198.18.6.2                198.18.8.2                198.18.5.1 
  -----------------------------------------------------------------------


![](./assets/image58.png)![](./assets/image59.png)

!!! note
  Please ensure to unselect the **V4 Uplink**

Navigate to ***Switching > Switch Settings*** section, let\'s change the MTU
for this lab to 1500,

![](./assets/image60.png)

Go back to ***Switching > Switches*** or Switch ports and configure port 4 as
access in VLAN 300 with the following parameters

![](./assets/image61.png)

Disable RSTP

![](./assets/image62.png)

Now the switch is ready for external connectivity.

### Configure OSPF

Cisco Meraki layer-3 MS switches support the use of the OSPF routing
protocol to advertise its subnets to neighboring OSPF-capable layer 3
devices. OSPF may be desirable in more complex network topologies with a
layered switch distribution, where static routes are not ideal. This
article outlines the OSPF implementation and configuration options
available on the Cisco Meraki MS platform, and walks through an example
packet capture for reference purposes.

More information about Catalyst Meraki OSPF capabilities can be found on
the following
[[link]{.underline}](https://documentation.meraki.com/MS/Layer_3_Switching/MS_OSPF_Overview)

Peer the C9300M switch with Router C8000v over VLAN 300 in OSPF area 0.

No configurations are required on the C8000V router.

![](./assets/image63.png)

Click on ***Switching > Configure > OSPF Routing***

![](./assets/image64.png)

Use the following settings:

![](./assets/image65.png)

Click on interface VLAN 300 and enable OSPF

![](./assets/image66.png)

The Catalyst Switch should have peered with C8000v router, confirm the
neighbor state under the L3 routing tab

![](./assets/image67.png)

### Configure Access Lists 

Click on ***Switching > Monitor > Switching*** and then click on POD# Catalyst switch

![](./assets/image68.png)

Click on port 3 and configure the following settings

![](./assets/image69.png)

Disable RSTP on this interface

![](./assets/image62.png)

Configure port 2 as the following

![](./assets/image70.png)

Connect to the host client using RDP and use the following Credentials

![](./assets/image71.png)![](./assets/image72.png)

From this host to ping 198.18.6.10, the ping test should be successful.

Using ACL's block this traffic, click on ***Switching > Configure > ACL***

![](./assets/image73.png)

From User-defined rules click on "add a rule" and use the following
settings

![](./assets/image74.png)

From the host ping test should now be failing towards 198.18.6.10

### DHCP server configuration

Click on ***Switching > under Configure > Routing & DHCP***

![](./assets/image75.png)

Choose VLAN 500 and configure it as DHCP server

![](./assets/image76.png)

Clock on save now DHCP is running in VLAN 500

### Access Policies

Access policies require connecting devices to authenticate against a
RADIUS server before they are granted network access.

These access policies are typically applied to ports on access-layer
switches, to prevent unauthorized devices from connecting to the
network.

Go to ***Switching > Access Policies*** and add a new Access Policy

![](./assets/image77.png)

Configure the following Single-Host Access Policy running Dot1X

![](./assets/image78.png)

Apply the new Access Policy in the switch port of interest.

Go to ***Switching > Switches or Switch ports*** and select any Access switch
port to apply the new Access Policy #1

![](./assets/image79.png)

The applied Access Policy will be visible on the switch port
configuration.

![](./assets/image80.png)

The host connected on this port will be required to authenticate against
Radius Server

### Adaptive policies (Trustsec)

This feature utilizes Security Group Tags (SGTs) to provide granular, IP
agnostic security policy and identity propagation that is compatible
with many other Cisco technologies.

The Adaptive Policy configuration on your Cisco Meraki Dashboard can be
largely broken into the 3 key steps explained below.

#### Creating the user groups

Navigate to ***Organization > Configure > Adaptive Policy*** to get to the
Adaptive policy page. The page should open to display the Groups tab.

![](./assets/image81.png)

Click on Add group. In the pop-up modal specify the group Name, SGT
Value, Description for the group,

![](./assets/image82.png)

Click on Review changes and on the subsequent modal click Submit to create the group.

Custom ACLs are used to perform custom permissions between SGTs. It is
best to configure smaller, purpose built, ACLs for services and compound
them in the custom permissions configuration.

Go to the Custom ACLs tab on the Adaptive Policy page, Click on Add
Custom ACL and configure the following values,

![](./assets/image83.png)

#### Defining traffic policies between groups.

Click on the Policies tab on the Adaptive policy page and select the
source and destination groups you want to modify the traffic policy for.

![](./assets/image84.png)

If you choose Allow, Deny or Default, you would be prompted to confirm
the change.

![](./assets/image85.png)

#### Applying Adaptive Policy to your Dashboard Networks.

Navigate to ***Organization > Configure > Adaptive Policy*** and click on the Networks tab.

![](./assets/image86.png)

Select the networks to be modified and Enable or Disable to apply or
remove Adaptive Policy from the selected networks.

![](./assets/image87.png)

Go to ***Switching > Switches or Switch ports*** and select any Access switch
port to enable Peer SGT and select an Adaptive Policy group,

![](./assets/image88.png)

This can be assigned as well during the radius authentication/authorization process

### Cloud CLI

Now you can run commands directly into Meraki Dashboard , this is just a
read-only console that can help to run commands for troubleshooting that
are not currently not supported from Dashboard.

![](./assets/image89.png)


### Smart Ports

SmartPorts aim to solve the problem of highly repetitive and error-prone port configurations. Whether you have the same or a variety of port settings and attributes at each of your sites, SmartPorts allow you to create a set of attributes once (the Profile). You can then bind the Profile to one or thousands of ports, making initial and ongoing configuration a breeze.

With SmartPorts, a Profile can be bound directly to a port from its configuration UI, or assigned to it dynamically with the help of Automation. An Automation is a user-defined sequential logic that allows the switch to detect and identify the device connected on a port and modify the port’s configuration using profiles.

Please go to ***Switching > Smart Ports.***
First, we need to create a Profile. Click on "+Add profile".
Configure the port with the values that you want and click Save.

![](./assets/portpr1.png)

Now move to the Automations tab and click on ***"+Add automation"***

![](./assets/portpr2.png)

After adding a name and description, click on ***"create your first trigger".***

From here, select the Profile that you just created and add a Match type. It could either be MAC or LLDP system description.<br>
In this case, we are going to choose ***"LLDP system description"***<br>
Finally, add a Match Criteria. For this example, we are going to use Meraki MR*<br>
Click on Add, then save the Automation and click Confirm.

![](./assets/portpr3.png)


In order to apply the Profile, now go back to your switch: ***Switching > Switches > PODX***
Then select any port that you want to apply the Smart Port to (this is just an example, since due to lab resources we don’t have an MR to test).

Click on Edit port, enable "Port profile", and select the Port Profile "Cisco Live", then click Update.

![](./assets/portpr4.png)

Now every time an MR is connected to that port, the device will be automatically configured with the parameters that you configured in the Port Profile.


### Port Schedule

Port schedule feature allows you to configure recurring time-based port
states (enable/disabled) easily with just a few clicks.

Navigate to ***Switching > under Configure > Port schedules***, you can
set up up to five custom port schedules.<br>
In the example below, "Energy
saving mode" is the name of our port schedule and enables ports seven
days a week between the hours of 8AM and 5PM PST.<br> The local time zone is
based on settings under ***Network-Wide > Configure > General***

![](./assets/image90.png)

![](./assets/image91.png)

Once you create a port schedule, simply apply it to desired ports under
***Switching > Monitor > Switch ports.***

![](./assets/image92.png)

### Configuration Templates

#### Network Template

A "site" in network deployment terms is usually the same as a
"network" in Dashboard terms; each site gets their own Dashboard
network. As such, when planning multiple sites to be configured the same
way, they will share a template network.

A network template is a network configuration that is shared by multiple
sites/networks. Individual site networks can be bound to a template
network, so changes to the template will trickle down to all bound
sites.<br> A new network can also be created based on a template, making it
easy to spin up new sites of the same type.

On Dashboard, navigate to ***Organization > Monitor > Configuration
templates*** and click Create a new template.

![](./assets/image93.png)

Bind the existing network POD# to the new Network Template

![](./assets/image94.png)

Once a network has been bound to this template, the template network
should appear in the network drop-down:

![](./assets/image95.png)

Any further changes made to this template will be applied to all the
switches of the bonded network.

#### Switch Template

If multiple switches on a site or network share the same port
configuration, they can easily be deployed and updated using switch
templates. Within a template network, a switch template defines the
per-port configuration for a group of switches.

Navigate to ***Switching > Configure > Switch*** templates and create a new switch template.

![](./assets/image96.png)

Select a descriptive name and the switch mode "C9300-24 (UX)"l to be
configured.

![](./assets/image97.png)

To configure the template, select View ports on this switch template.

![](./assets/image98.png)

Navigate back to the switch template under ***Switching > Configure > Switch templates > Template name "Cisco Live"***.

Select one or more switches, then click Bind to profile:

![](./assets/image99.png)

![](./assets/image100.png)

All bound switches will now use the port configuration set in the switch
templates. Any changes made in the template will now affect all bound
switches.

![](./assets/image101.png)

### Staged upgrades

!!! note
   The intention of this section is informative only, please do not
  perform the upgrade as it could take several minutes. 

Staged Upgrades allows administrators to divide a network of switches
into smaller groups which can have firmware upgraded at separate times.

With Staged upgrades, administrators can schedule, pause, and rollback
firmware upgrades in stages, allowing for more flexibility in the
upgrade process.

Click on ***Switching > Staged upgrades***

![](./assets/image102.png)

Click on "Create Group"

![](./assets/image103.png)

Create the following group, group name "POD#" and add POD1 switch from
the list on the right-hand side to the group

![](./assets/image104.png)

![](./assets/image105.png)

Click on "Save changes"

Click on  ***Organization > Firmware Upgrades > schedule upgrades***

Select the Network and click on "schedule upgrades"

![](./assets/image106.png)

Select the firmware version from the drop-down menu and click next

![](./assets/image107.png)

Select the option of preference and click next

![](./assets/image108.png)

A confirmation dialog will appear, in this case our lab is running the
latest version, and no upgrades will be scheduled otherwise the
confirmation will summarize the switching upgrade and the upgrade task
will be scheduled.

![](./assets/image109.png)

??? tip "Congratulations"
    **You have finished the Catalyst cloud management part**
