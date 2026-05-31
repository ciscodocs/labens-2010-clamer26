## Learning Objectives

The purpose of this lab is to help you familiarize yourself with
Cloud-Native IOS XE Configuration Source:Device and Configuration Source:Cloud Mode

Over the course of this lab, you will learn how to onboard switches to
Cloud Native IOS XE, you also will be able to test some
of the features that Meraki Catalyst offers.

The LAB provides a comprehensive overview of how to leverage Meraki
Cloud for Catalyst switches, Meraki provides an open extensible Cloud
platform that customers and partners can use to manage and monitor their
network devices.

Upon completion of this lab, you will know:

- What Configuration Source:Device Mode is
- Onboarding process for Configuration Source:Device Mode
- Features available for Configuration Source:Device Mode
- What Configuration Source:Cloud Mode is
- Onboarding process for Configuration Source:Cloud Mode
- Some of the available configurations for Configuration Source:Cloud Mode.

## Prerequisites

- Basic understanding of IOS CLI
- Basic understanding of Meraki Dashboard

Disclaimer

This training document is aimed at familiarizing with Catalyst Cloud-Native IOS XE Configuration Source:Device and Configuration Source:Cloud. 
Although the lab design and configuration examples could be used as a reference, it's not a real
design, thus not all recommended features are used, or enabled
optimally. For design-related questions please contact your
representative at Meraki or a Meraki partner.
  
## Lab Topology

This Walk-in-Lab has 5 PODS available.
<figure markdown>
  ![](./assets/image1.png){ width="500" }
</figure>


Each pod consists of:

- Catalyst C9300-24UX -- Device SVI is configured with a DHCP address of
  VLAN 100 POD's subnet "198.18.129.151"

- Meraki Dashboard admin access (PODX)

Please make sure that you know your assigned POD number and do not
change the settings and configuration created by other users using the
same Meraki Dashboard.

Cat8k/C9300v devices are simulations done using Cisco Modeling Lab (CML)

Meraki Dashboard -- Dashboard can be accessed via a web browser using this [link](https://account.meraki.com/secure/login/dashboard_login)

##  Lab Access

!!! note
    LAB Proctor will provide you the POD# and the VPN access.

### Accessing Switch Console

Once you VPN into the assigned POD

The intention of this lab is to be familiarized with the process of
Catalyst Cloud Native IOXE Device and Cloud Mode; we only need one single SSH
connection to the Cat9300

Using the terminal of your choice (for example putty) SSH to the switch

<b><u><a href="ssh://198.18.129.151">ssh://198.18.129.151</a></u></b>

Please use the following username related to your assigned pod \#

  -------------------------------------------------------------------------
       POD #            username           password            enable
  ----------------- ------------------ ------------------- ----------------
          1             CiscoLive           CiscoLive         CiscoLive

          2             CiscoLive           CiscoLive         CiscoLive

          3             CiscoLive           CiscoLive         CiscoLive

          4             CiscoLive           CiscoLive         CiscoLive

          5             CiscoLive           CiscoLive         CiscoLive
  -------------------------------------------------------------------------

###  Dashboard Access

Dashboard can be accessed with the following information
[https://dashboard.meraki.com](https://account.meraki.com/secure/login/dashboard_login)

  -----------------------------------------------------------------------
       POD #                 username                   password
  ----------------- ----------------------------- -----------------------
          1          labmer-2000-pod1@cisco.com        CiscoLive2026

          2          labmer-2000-pod2@cisco.com        CiscoLive2026

          3          labmer-2000-pod3@cisco.com        CiscoLive2026

          4          labmer-2000-pod4@cisco.com        CiscoLive2026

          5          labmer-2000-pod5@cisco.com        CiscoLive2026
  -----------------------------------------------------------------------

