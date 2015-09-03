==Description==
Thanks to Karaf, it is possible to automate to some degree the installation and update of bundles (at least during startup). But to enable manual deployment and update of bundles in several remote uAAL instances, we included Apache ACE (Instead of trying to develop a new uAAL Manager from scratch).

===Features===
*N_SCALA_1: A remote maintenance tool should be available to perform the update of several thousands of installation almost automatically.

===Artifacts===
No artifact was developed nor is available in our repositories. Instead, we rely on Apache ACE bundles, and its dependencies (check sections below).

==Installation==
There are two parts in Apache ACE: Each instance where bundles will be pushed (deployed or updated) is a "Target". All targets connect to a central "Server", which is the one providing the centralized interface where deployers can assign bundles to targets.

===Target===
In each of the instances acting as targets, the following bundles must be installed:

*org.apache.felix/org.apache.felix.dependencymanager/3.1.0
*org.apache.felix/org.apache.felix.dependencymanager.shell/3.0.1
*org.apache.ace/org.apache.ace.agent/2.0.1

Notice that unlike uAAL Managers, the Middleware is not required. Versions can be upgraded at your risk. These ones are checked to be working. While Felix bundles are deployed in Maven central Repository, the version 2.0.1 of ACE is deployed in uAAL 3rd party repository.

Another way to include ACE in a Target is to use the ACE Karaf feature (uAAL-RI.Ace.Target) from the Remote Interoperability features.

===Server===
TBC

The ACE Server is also composed of bundles, but due to its complexity, and to avoid intermingling with uAAL, it is not provided as a Karaf feature. Instead, the Server can be run as a standalone executable, available for download from ''here''. Once downloaded, execute ''ace.bat'' and access the URL as configured (see below). We recommend running ACE server only when you want to make use of it, but it can be kept running in the server if you wish and can afford the resources.

==Configuration==

===Target===
The ACE target bundle reads from the system properties, which can be set as usual in ''etc/system.properties'' in Karaf. [http://ace.apache.org/docs/user-guide.html#target-configuration Here] you can see all possible configuration options, but these are the most important ones, that you must always set:

{| border="1" style="cellspacing=0; bordercolor=gray; align=left; valign=top;"
! align="left" bgcolor="#DDDDDD" | Property
! align="left" bgcolor="#DDDDDD" | Unit
! align="left" bgcolor="#DDDDDD" | Default
|-
| colspan="3" |  agent.identification.agentid
|-
|Identifier of the Target.
|String
|defaultTargetID
|-
| colspan="3" |  agent.discovery.serverurls
|-
|The URL (with port) of the ACE server to connect to, from which bundles will be deployed.
|String URL
|http://localhost:8080
|}

===Server===

===Security===

==How to use ACE==