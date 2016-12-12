# Readme

See our video demo [here](https://www.youtube.com/watch?v=FgDC79wvx9g) or through the url: [https://www.youtube.com/watch?v=FgDC79wvx9g](https://www.youtube.com/watch?v=FgDC79wvx9g)

Download and play with our app [here](https://play.google.com/store/apps/details?id=edu.cmu.infosec.privacyfirewall) or search in Google Play using key work `Privacy Firewall`


## Feature
• Reveal Data Recipient, Traces recipient countries ad organizations of leaving data

• No Root Requirement, Use VPN Service to relay the IP Packets

• Detect Sensitive Info, Screens the content of leaving IP Packets for sensitive data

• Filter IP Address, Blocks suspicious connections in real time

• Displays the number of permissions requested by each application

• Presents the number of connections of each application

• Warns you the potential sensitive info leaks

• Views Connection Details: To Whom, Where, and What Data gets sent

• Pro-actively set filters to block untrusted IP recipients

• Choose to allow or block connections based on the information revealed
## Usage
How to run our app.

Open the VPN through the vpn switch in Navigation Drawer. There may be a notification if you are the first time start the vpn. Click OK to start our firewall. 

![](https://github.com/ddcv/Fall2016_InfoSecProject/blob/Notification/Howtostart.jpeg =250x)
<img src="https://github.com/ddcv/Fall2016_InfoSecProject/blob/Notification/Howtostart.jpeg" alt="Drawing" style="width: 200px;"/>

## Poster

![](https://github.com/ddcv/Fall2016_InfoSecProject/raw/Notification/poster-final%400%2C5x.png)

## Privacy Policy
We value users' privacy. See our privacy policy [here](http://ec2-52-87-198-50.compute-1.amazonaws.com/), or through the link in our [Google play page](https://play.google.com/store/apps/details?id=edu.cmu.infosec.privacyfirewall).


## File Description

```
app
 │  app.iml
 │  build.gradle
 │  CMakeLists.txt - Make file for NDK code
 │  
 └─src
     │
     ├─androidTest
     │  └─java
     │      └─edu
     │          └─cmu
     │              └─infosec
     │                  └─privacyfirewall
     │                          ExampleInstrumentedTest.java
     │                          
     └─main
        │  AndroidManifest.xml
        │  
        ├─cpp
        │  │
        │  │  
        │  └─network  - NDK Network Module C Code
        │          dhcp.c - Deal with DHCP
        │          dns.c - Deal with DNS
        │          icmp.c - Deal with ICMP
        │          ip.c - Deal with IP protocol
        │          network.c - Main functions are here
        │          network.h - header file
        │          pcap.c - Deal with PCAP
        │          session.c - Session functions
        │          tcp.c - Deal with TCP connection
        │          udp.c - Deal with UDP connection
        │          util.c - util functions
        │          
        └─java
           └─edu
               └─cmu
                   └─infosec
                       └─privacyfirewall
                           │  Allowed.java - Used by JNI code
                           │  AnimListener.java - Used for adding animation
                           │  ApplicationDatabase.java - Application Database storing Application information 
                           │  ConnectionDatabase.java - Connection Database storing each connection
                           │  ContextUtil.java - Utility for providing context
                           │  DataBaseController.java - Database controller implementing Database Interface
                           │  DatabaseInterface.java - Database interface providing database insert, update, delete, search function
                           │  DetailActivity.java - Application Detail Activity
                           │  DetailAddNewRuleListener.java - Event listener for adding new filter rule
                           │  FireWallVPNService.java - VPNService for firewall
                           │  IPPacket.java - IP Packets class used in Java Code
                           │  MainActivity.java - Main Activity displaying all the allications
                           │  MainAddNewRuleListener.java - Event listener for adding new global filter rule
                           │  Monitor.java - Monitor all the IP packets
                           │  NetUtils.java - Utility for finding which allpication sends which packet
                           │  Packet.java - Used by JNI code
                           │  RecyclerItemClickListener.java - Event listener for modify filter rule of each connection
                           │  ResourceRecord.java - Resource Record
                           │  RuleDatabase.java - Rule database storing filter rule information
                           │  TipViewController.java - Used for sending notification
                           │  traceIPAddr.java - Used for tracing organization and country of each destination IP
                           │  ViewContainer.java - Used for sending notification
                           │  
                           ├─adapter
                           │      ApplicationAdapter.java - Used for displaying all the application in main activity
                           │      
                           ├─entity
                           │      AppInfo.java - application entity
                           │      ConInfo.java - connection entity
                           │      
                           └─itemanimator
                                   CustomItemAnimator.java - Used for adding animation
                                   ReboundItemAnimator.java - Used for adding animation
```
