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
## Demo

## Usage

## Poster

## Privacy Policy
We value users' privacy. See our privacy policy [here](http://ec2-52-87-198-50.compute-1.amazonaws.com/), or through the link in our [Google play page](https://play.google.com/store/apps/details?id=edu.cmu.infosec.privacyfirewall).


## File Description

```
app
 │  app.iml
 │  build.gradle
 │  CMakeLists.txt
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
        │  │  test.c
        │  │  
        │  └─network
        │          dhcp.c
        │          dns.c
        │          icmp.c
        │          ip.c
        │          network.c
        │          network.h
        │          pcap.c
        │          session.c
        │          tcp.c
        │          udp.c
        │          util.c
        │          
        └─java
           └─edu
               └─cmu
                   └─infosec
                       └─privacyfirewall
                           │  Allowed.java
                           │  AnimListener.java
                           │  ApplicationDatabase.java - Application Database storing Application information 
                           │  ConnectionDatabase.java - Connection Database storing each connection
                           │  ContextUtil.java - Utility for providing context
                           │  DataBaseController.java - Database controller implementing Database Interface
                           │  DatabaseInterface.java - Database interface providing database insert, update, delete, search function
                           │  DetailActivity.java - Application Detail Activity
                           │  DetailAddNewRuleListener.java - Event listener for adding new filter rule
                           │  FireWallVPNService.java
                           │  IPPacket.java
                           │  MainActivity.java - Main Activity displaying all the allications
                           │  MainAddNewRuleListener.java - Event listener for adding new global filter rule
                           │  Monitor.java
                           │  NetUtils.java
                           │  Packet.java
                           │  RecyclerItemClickListener.java
                           │  ResourceRecord.java
                           │  RuleDatabase.java
                           │  TipViewController.java
                           │  traceIPAddr.java
                           │  ViewContainer.java
                           │  
                           ├─adapter
                           │      ApplicationAdapter.java
                           │      
                           ├─entity
                           │      AppInfo.java
                           │      ConInfo.java
                           │      
                           └─itemanimator
                                   CustomItemAnimator.java
                                   ReboundItemAnimator.java
```
