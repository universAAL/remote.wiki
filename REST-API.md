==Description==
The REST API allows to access an instance of universAAL running in a server, by calling the basic functionality of the buses through a fully RESTful API. Only Service and Context buses are usable, there is still no practical use for connecting to the UI bus in this manner.

[[REST-API#REST_API | Jump straight to the API]]

===Bundles===
{|
! align="left" colspan="2" | Artefact: ''REST-API Manager''
|-
| Maven artefact
| org.universAAL.remote / ri.rest.manager
|-
| Pax Composite bundle
| scan-composite:mvn:org.universAAL.remote/ri.rest.manager/'''x.y'''.0/composite
|-
| Karaf Feature
| uAAL-RI.RESTAPI
|-
| Maven Site
| https://universaal.github.io/remote/ri.rest.manager/index.html
|}

===Features===
*General consideration of communication ways and protocols
*Solutions for data exchange with service providers
*Access by the user from outside and reaching the user when outside
*Interoperability with other spaces
<!--
 ===Artifacts===
The following Maven artifacts, bundles and libraries from the [https://github.com/universAAL/remote Remote Interoperability repository] are all related to the Remote API module.
*[https://github.com/universAAL/remote/tree/master/ri.rest.manager '''org.universAAL.remote/ri.rest.manager''']: The core of the REST API manager.
-->
==Installation==
For running the REST API Manager you will need to run '''Karaf version 3.X or greater''', and '''Apache CXF JAXRS'''. If you use [Karaf 3.X universAAL distro](https://github.com/universAAL/distro.karaf) you can just install the feature ''uAAL-RI.RESTAPI'' from the Remote Interoperability Karaf features, which includes everything. If you want to use Karaf 4.X or are having trouble with the feature, you can follow these steps (changing CXF version numbers 3.0.2 for the latest one):

#Run Karaf version 3.0.X<ref>You can use our 3.0.X distros from distro.karaf repo. But if you want to prepare one yourself, just download it from Apache Karaf and perform these changes:
#In the file ''org.apache.karaf.features.cfg'' in ''etc'' folder, add ''mvn:org.universAAL/uAAL.karaf.feature/3.4.1-SNAPSHOT/xml/features'' (or other version you want) to the ''featuresRepositories'' property
#In the file ''org.ops4j.pax.url.mvn.cfg'' in ''etc'' folder, add the uAAL repos to the ''org.ops4j.pax.url.mvn.repositories'' property (check our distros for example)
#In the file ''system.properties'' copy the properties under ''#uAAL configuration'' from one of our distros
</ref>: The latest versions of CXF require osgi packages version > 1.6.0, so Karaf 2.X does not work. 
#In Karaf, install the CXF feature repo (this example is with 3.0.2, but check for newer 3.0.X versions): '''feature:repo-add http://repo1.maven.org/maven2/org/apache/cxf/karaf/apache-cxf/3.0.2/apache-cxf-3.0.2-features.xml'''
#Install the feature cxf-jaxrs: '''feature:install cxf-jaxrs'''
#Install and start the Jetty Transports bundle: '''install mvn:org.apache.cxf/cxf-rt-transports-http-jetty/3.0.2'''
#Restart Karaf: The JAXRS feature is susceptible to race conditions and may miss some classes when installing it the first time with these instructions. Restarting Karaf before installing the REST manager ensures that everything is in place. This should prevent "Cannot find any registered HttpDestinationFactory from the Bus" errors later, but if they appear, it is because JAXRS didn't have to time to boot up before the REST API Manager.
#Install the REST manager: Install the feature uAAL-RI.RESTAPI to install all needed bundles or do it manually. You would need:
*...Middleware bundles...
*...An implementation for OSGi HTTP Service... (OPS4J Pax Web is usually included by default in the uAAL Karaf distros. Otherwise install feature ''http'' or all the needed bundles independently)
*org.apache.derby/derby/10.10.1.1 ([http://db.apache.org/derby/ Apache Derby DB] - see "Persistence" below)
*com.google.android.gcm/gcm-server/1.0.3 ([https://code.google.com/p/gcm/ Google Cloud Messaging for Android]. Not available in public repositories, it was deployed in [http://depot.universaal.org/nexus/#view-repositories;thirdparty~browsestorage uAAL Nexus]. Add it to your list of repositories)
*org.universAAL.remote/ri.rest.manager/x.y.z

==Configuration==

The following system properties can be set to configure the REST API Manager. They can be set for instance in Karaf in the system.properties file in /etc. Default values are usually enough, but setting the Server GCM Key to your server's own is important if GCM Push messages are going to be used.

{| border="1" style="cellspacing=0; bordercolor=gray; align=left; valign=top;"
! align="left" bgcolor="#DDDDDD" | Property
! align="left" bgcolor="#DDDDDD" | Unit
! align="left" bgcolor="#DDDDDD" | Default
|-
| colspan="3" |  org.universAAL.ri.rest.manager.serv.user
|-
|User part of the Authorization header used by the Server when sending callbacks to clients.
|String
|RemoteAPI
|-
| colspan="3" |  org.universAAL.ri.rest.manager.serv.pass
|-
|Password part of the Authorization header used by the Server when sending callbacks to clients.
|String
|RemoteAPI
|-
| colspan="3" |  org.universAAL.ri.rest.manager.serv.host
|-
|Host address and port where the REST API will be deployed.
|String
|http://localhost:9000/
|-
| colspan="3" |  org.universAAL.ri.rest.manager.debug.log
|-
|If true enables the logging of additional messages that could contain sensitive information about clients. Use it only for testing.
|Boolean
|false
|-
| colspan="3" |  org.universAAL.ri.rest.manager.gcm.key
|-
|Google Cloud Messaging Project Number. Every server that deploys the Remote API Manager will require its number. Details on how to obtain it can be found in http://developer.android.com/google/gcm/gs.html
|String
|Test GCM key of UPV
|-
| colspan="3" |  org.universAAL.ri.rest.manager.gcm.dry
|-
|If true activates the "dry" mode of GCM. In "dry" test mode, the REST API Manager can send push messages to the GCM server, but these are not actually forwarded to the clients.
|Boolean
|false
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.class
|-
|Fully qualified name (e.g. org.universAAL.ri.api.manager.server.persistence.PersistenceDerby) of the class that implements the database persistence interface. The REST API Manager includes a Derby implementation by default but you can use Bundle Fragments to include other implementations.
|Class name
|PersistenceDerby
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.path
|-
|Part of the database URL that represents where the database itself will be placed. The type of value may vary depending on the implementation. For the default Derby database, it is the path from the root Derby folder where the DB will be placed. '''Important''': When running in Linux, add a dot at the beginning, for instance: ./RAPIPersistence
|Database URL
|{Karaf Data}/ri.rest.manager/RESTPersistence
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.cryptokey
|-
|Boot password used for encrypting the whole database. Encryption depends on the implementation of the database. When using Derby (by default), encryption cannot be turned off. If you do not provide your own Key here, the default one will be used. This must always have the same value: once the DB is created, it is encrypted with this password, it cannot be re/de-crypted unless the key is changed manually in the DB, or the DB is removed. Should be at least 16 characters.
|String
|''Ask developer''
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.user
|-
|User ID for accessing the DB. The default Derby DB has to be set up with its own properties in order to enable User authentication. Once authentication and users are set up, use this property to define the user accessing the DB. If not set, no user will be used.
|String
|None
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.pass
|-
|Password of the user for accessing the DB.
|String
|None
|-
| colspan="3" |  org.universAAL.ri.rest.manager.db.remove
|-
|For maintenance purposes, minimum age, in milliseconds, at which the data will be removed in the DB (data older than this will be removed). Negative values disable this feature.
|Milliseconds (Long-parseable)
| -1l
|}

The JAXRS implementation will take care of most HTTP handling, but the HTTP service can be configured according to your needs. Configuration options depend on the implementor of the OSGi Http Service. For Pax Web<ref>Pax Web uses Jetty server. One of the configuration options of Jetty is the Connector class to use. Theoretically, using a SelectChannelConnector suits better uAAL because it is better for lots of clients with scarce connections (also saves memory but dereases response time). However, there is a bug that prevents its usage if using Java JDK versions earlier than 1.7u06. In that case use BlockingChannelConnector</ref>, these can be found on https://ops4j1.jira.com/wiki/display/paxweb/Basic+Configuration .

===Persistence===
To avoid losing any registered resources if the server goes off for whatever reason, the posted resources are backed up in a database. By default the current implementation uses Apache Derby (see dependencies), and it will be stored in the folder RESTPersistence inside the configured Apache Derby data folder. Removing the database will create a new empty one and require remote nodes to post again. A maintenance feature is included that will remove entries in the database older than a configured period of time (see Configuration).

Additional database implementations can be used by implementing Bundle Fragments that implement the org.universAAL.ri.rest.manager.server.persistence.Persistence interface (check source code).

===Security===
The REST API uses Basic HTTP Authentication. The "user" part of the Authorization header uniquely identifies your client. The "password" part is a password defined by your own client. This is saved the first time ever your client performs a request, after that it must always be the same. This is used to avoid other clients sending requests on your behalf. Take into account that Basic Authentication does not provide enough security by itself. Therefore it is recommended that an HTTPS connection is provided by the server. The REST API Feature uses the Jetty server included by default. To configure SSL certificates you can [http://www.eclipse.org/jetty/documentation/current/configuring-ssl.html check this out] but for actually enabling SSL you need to set [https://ops4j1.jira.com/wiki/spaces/paxweb/pages/12059277/SSL+Configuration this configuration].

In short, you need to set these properties in configuration file ''org.ops4j.pax.web.cfg'' in ''etc/'' folder:
 org.osgi.service.http.enabled=false
 org.osgi.service.http.secure.enabled=true
 org.ops4j.pax.web.ssl.keystore={path to your keystore}
 org.ops4j.pax.web.ssl.password={password to your keystore}
 org.ops4j.pax.web.ssl.keypassword={key password to your keystore}
 org.osgi.service.http.port.secure={port for ssl}

And then set the ''org.universAAL.ri.rest.manager.serv.host'' property in ''system.properties'' in ''/etc'' folder to be a relative path (e.g. /example) instead of an absolute one (e.g. <nowiki>http://yourserver.com:9000/example</nowiki>). The API will then be deployed according to your settings (e.g. <nowiki>https://yourserver.com:{port for ssl}/cxf/example</nowiki>). Notice the '''/cxf''' node in the path. This is because of using relative host name, which is necessary to accept the SSL configuration<ref>You can change '''/cxf''' to any other string you prefer: Create or edit a file in ''/etc'' called org.apache.cxf.osgi.cfg with the content org.apache.cxf.servlet.context=/somethingelse . You may need to set in ''system.properties'' this: ''cxf.config.file.url=file:///{path to the org.apache.cxf.osgi.cfg}''
 or this: ''cxf.config.file=./etc/org.apache.cxf.osgi.cfg''</ref>.

The authentication information is persisted in the Derby Database of the REST API. Thus the DB must also be properly protected. In order to reset a password, a DB administrator can change the value, or remove it to let the client send a new one. Passwords are stored in a separate table and will not be removed by the auto-removal maintenance feature.

When your client receives callbacks from the server, these will carry an Authorization header with the user and password described in Configuration.

===Multi-tenancy===
The REST API provides support for multi-tenancy in the server. The posted Space (see the API below) is used as the multi-tenancy "scope" in the server. Applications in the server that are multi-tenant-aware can address one, many, all or none of the tenants connected through REST API (just like when they are connected through the multi-tenancy Gateway or R-API). Currently the REST API imposes no restriction on the value of the "scope". It can be any arbitrary String so it is up to the clients to provide a value with the format of a "scope".

==REST API==
The REST API works by handling the basic uAAL-based resources: Spaces representing tenants can hold Context Subscribers, Context Publishers, Service Callees and Service Callers. Subscribers and Callees can receive Context Events and Service Calls respectively, and send them to the client through a callback. Publishers and Callers can be used to post Context Events and Service Requests to the server. ''(The {url} currently defaults to the host address, port 9000)''

{| border="1" style="cellspacing=0; bordercolor=gray; align=left; valign=top;"
! align="left" bgcolor="#DDDDDD" | URL
! align="left" bgcolor="#DDDDDD" | METHOD
! align="left" bgcolor="#DDDDDD" | INPUT
! align="left" bgcolor="#DDDDDD" | OUTPUT
|-
| rowspan="1" | {url}/uaal
| GET
| 
| {url}/uaal/spaces
|-
| rowspan="2" | {url}/uaal/spaces
| GET
| 
| Space (json/xml list)
|-
| POST
| Space (json/xml)
| 
|-
| rowspan="3" | {url}/uaal/spaces/{myspace}
| GET
| 
| {url}/uaal/spaces/{myspace}/context
{url}/uaal/spaces/{myspace}/service
|-
| PUT
| Space (json/xml)
| 
|-
| DELETE
| 
| 
|-
| rowspan="1" | {url}/uaal/spaces/{myspace}/context
| GET
| 
| {url}/uaal/spaces/{myspace}/context/publishers
{url}/uaal/spaces/{myspace}/context/subscribers
|-
| rowspan="2" | {url}/uaal/spaces/{myspace}/context/publishers
| GET
| 
| Publisher (json/xml list)
|-
| POST
| Publisher (json/xml)
| 
|-
| rowspan="4" | {url}/uaal/spaces/{myspace}/context/publishers/{mypub}

''ATTENTION: When POSTing events here, make sure they have no ContextProvider or they have the same one you used to create this publisher''
| GET
| 
| Publisher (json/xml)
|-
| POST
| One ContextEvent (text/plain Turtle) or Many ContextEvent (json/xml)
| 
|-
| PUT
| Publisher (json/xml)
| 
|-
| DELETE
| 
| 
|-
| rowspan="2" | {url}/uaal/spaces/{myspace}/context/subscribers
| GET
| 
| Subscriber (json/xml list)
|-
| POST
| Subscriber (json/xml)
| 
|-
| rowspan="3" | {url}/uaal/spaces/{myspace}/context/subscribers/{mysub}
| GET
| 
| Subscriber (json/xml)
|-
| PUT
| Subscriber (json/xml)
| 
|-
| DELETE
| 
| 
|-
| rowspan="1" | {url}/uaal/spaces/{myspace}/service
| GET
| 
| {url}/uaal/spaces/{myspace}/service/callers
{url}/uaal/spaces/{myspace}/service/callees
|-
| rowspan="2" | {url}/uaal/spaces/{myspace}/service/callers
| GET
| 
| Caller (json/xml list)
|-
| POST
| Caller (json/xml)
| 
|-
| rowspan="4" | {url}/uaal/spaces/{myspace}/service/callers/{mycer}
| GET
| 
| Caller (json/xml)
|-
| POST
| ServiceRequest (text/plain Turtle)
| ServiceResponse (text/plain Turtle)
|-
| PUT
| Caller (json/xml)
| 
|-
| DELETE
| 
| 
|-
| rowspan="2" | {url}/uaal/spaces/{myspace}/service/callees
| GET
| 
| Callee (json/xml list)
|-
| POST
| Callee (json/xml)
| 
|-
| rowspan="4" | {url}/uaal/spaces/{myspace}/service/callees/{mycee}
| GET
| 
| Callee (json/xml)
|-
| POST
| ServiceResponse (text/plain Turtle)
| 
|-
| PUT
| Callee (json/xml)
| 
|-
| DELETE
| 
| 
|}

===Callbacks===
For server-to-client communication you can register callbacks where appropriate: Context Subscribers and Service Callees, where your client will receive Context Events and Service Calls, respectively. For this you must register a callback endpoint. You can pass a generic callback endpoint to your whole space when you post it, or individual '''optional''' callback endpoints for each Subscriber or Callee. In the latter case these more specific endpoints override the one of the space.

Whenever a Context Event or Service Call has to be sent to Subscriber or Callee, it will be sent through that endpoint. There are two types of endpoints.
*If the value you passed is a URL, then the Context Event or Service Call will be sent there as the text/plain-encoded, Turtle-formatted, body of a HTTP POST request.
*Otherwise it will be considered a Google Cloud Messaging key, and it will be sent as a GCM message there, with the appropriate fields:
**method: SENDC or CALLS
**to: ID of the Subscriber or Callee
**param: RDF Turtle serialization of the Event or Call

Remember that when a Service Call arrives at your Callee endpoint, you need to return a response. The HTTP request you got there will contain a query parameter "o" with an identifier for the Service Call (''something like http://mycallback?o=unique-call-identifier''). First, make sure you reply HTTP OK before sending a response, since the REST API will not expect it until it confirms you got the request. Then, send the Turtle-serialized ServiceResponse to the POST method of your Callee URL, appending a query parameter "o" with the identifier you got before (''something like http://myuaal/uaal/spaces/1/service/callees/2?o=unique-call-identifier''). <!--This ServiceResponse must have a property '''http://ontology.universAAL.org/uAAL.owl#originCall''' witht he value of the URI of the Service Call that you got.-->

===Format of body content===
POST and PUT methods need a properly formatted resource as input in the HTTP request body. Some other REST API methods also return values in their body. These are some examples for each of the resources, in JSON (application/json) and XML (application/xml). All the "link" elements can be removed because they will be ignored anyway.

In some other methods the inputs or outputs are directly uAAL elements: ContextEvent, ServiceRequest and ServiceResponse. In these cases, use 'text/plain;charset=UTF-8' as content type, and the value is the RDF Turtle serialization of those elements. However, you can POST several ContextEvent in a single request. To do so, you will have to bundle them into a xml or json body with an "eventbundle" root with N "event" child elements (see example below). This is only available in 3.4.2-SNAPSHOT.

'''JsonLD: ''': In all endpoint who can receive json data,  you can send a JsonLD document inside "profile" property of body request. The given JsonLD struture is described in [JsonLD documentation](https://www.w3.org/TR/json-ld11/#json-ld-grammar), and it must be sended in [compacted](https://www.w3.org/TR/json-ld11/#example-126-compact-form-of-the-sample-document-once-sample-context-has-been-applied) or [expanded](https://www.w3.org/TR/json-ld11/#example-123-expanded-form-for-the-previous-example)form. Once json is received, it will be validated, expanded (if the given json is not expanded yet) and processed to universAAL internal data representation. All of considerations of json content (properties, values,etc) are the same as Turtle, so please check Calle profile data example mentioned in this document before work in JsonLD

'''ATTENTION!!!''': When you send Turtle content in the body of any of message, make sure the first statement is one that has the "root" element as subject. For instance when sending a Context Event, make sure that (after prefixes) the first statement is one of those with the event URI as the subject (this is because of [https://github.com/universAAL/middleware/issues/498 this issue])

'''Space'''

```json
 {
   "space": {
     "@id": "23",
     "callback": "callbackURLorGCMkey",
     "link": [
       {
         "@href": "/uaal/spaces/23",
         "@rel": "self"
       },
       {
         "@href": "/uaal/spaces/23/context",
         "@rel": "context"
       },
       {
         "@href": "/uaal/spaces/23/service",
         "@rel": "service"
       }
     ]
   }
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <space id="23">
     <link href="/uaal/spaces/23" rel="self"/>
     <link href="/uaal/spaces/23/context" rel="context"/>
     <link href="/uaal/spaces/23/service" rel="service"/>
     <callback>callbackURLorGCMkey</callback>
 </space>
```

'''Publisher'''

```json
 {
  "publisher": {
    "@id": "6",
    "link": {
      "@href": "/uaal/spaces/23/context/publishers/6",
      "@rel": "self"
    },
    "providerinfo": "Java-encoded Serialization of ContextProvider. Check CALLEE for example of right serial format."
  } 
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <publisher id="6">
    <link href="/uaal/spaces/23/context/publishers/6" rel="self"/>
    <providerinfo>XML-encoded Serialization of ContextProvider. Check CALLEE for example of right serial format</providerinfo>
 </publisher>
```

'''Multiple Events to a Publisher'''

```json
 {
   "eventbundle": {
     "event": [
       "Java-encoded Serialization of ContextEvent",
       "Java-encoded Serialization of ContextEvent",
       "Java-encoded Serialization of ContextEvent"
     ]
   }
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <eventbundle>
    <event>XML-encoded Serialization of ContextEvent</event>
    <event>XML-encoded Serialization of ContextEvent</event>
    <event>XML-encoded Serialization of ContextEvent</event>
 </eventbundle>
```

'''Subscriber'''

```json
 {
  "subscriber": {
    "@id": "6",
    "link": {
      "@href": "/uaal/spaces/23/context/subscribers/6",
      "@rel": "self"
    },
    "callback": "callbackURLorGCMkey",
    "pattern": "Java-encoded Serialization of ContextEventPattern. Check CALLEE for example of right serial format."
  }
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <subscriber id="6">
    <link href="/uaal/spaces/23/context/subscribers/6" rel="self"/>
    <callback>callbackURLorGCMkey</callback>
    <pattern>XML-encoded Serialization of ContextEventPattern. Check CALLEE for example of right serial format.</pattern>
 </subscriber>
```

'''Caller'''

```json
 {
  "caller": {
    "@id": "6",
    "link": {
      "@href": "/uaal/spaces/23/service/callers/6",
      "@rel": "self"
    }
  }
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <caller id="6">
    <link href="/uaal/spaces/23/service/callers/6" rel="self"/>
 </caller>
```

'''Callee'''

```json
 {
  "callee": {
    "@id": "6",
    "link": {
      "@href": "/uaal/spaces/23/service/callees/6",
      "@rel": "self"
    },
    "callback": "callbackURLorGCMkey",
    "profile": "\n@prefix owl: <http://www.w3.org/2002/07/owl#> .\n@prefix ns: <http://www.daml.org/services/owl-s/1.1/Profile.owl#> .\n@prefix ns1: <http://www.daml.org/services/owl-s/1.1/Service.owl#> .\n@prefix ns2: <http://ontology.universAAL.org/ProfilingServer.owl#> .\n@prefix ns3: <http://ontology.universAAL.org/Profile.owl#> .\n@prefix : <http://www.daml.org/services/owl-s/1.1/Process.owl#> .\n_:BN000000 ns1:presentedBy ns2:servA ;\n  a ns:Profile ;\n  ns:has_process ns2:servAProcess ;\n  ns:hasResult [\n    :withOutput (\n      [\n        a :OutputBinding ;\n        :toParam ns2:argAo ;\n        :valueForm \"\"\"\n          @prefix : <http://ontology.universAAL.org/Service.owl#> .\n          _:BN000000 a :PropertyPath ;\n            :thePath (\n              <http://ontology.universAAL.org/Profile.owl#controls>\n            ) .\n          \"\"\"^^<http://www.w3.org/1999/02/22-rdf-syntax-ns#XMLLiteral>\n      ]\n    ) ;\n    a :Result\n  ] ;\n  ns:hasOutput (\n    ns2:argAo\n  ) .\nns2:argAo a :Output ;\n  :parameterType \"http://ontology.universAAL.org/Profile.owl#User\"^^<http://www.w3.org/2001/XMLSchema#anyURI> .\nns2:servA a ns3:ProfilingService ;\n  <http://ontology.universAAL.org/uAAL.owl#instanceLevelRestrictions> (\n    [\n      a owl:Restriction ;\n      owl:allValuesFrom ns3:User ;\n      owl:onProperty ns3:controls\n    ]\n  ) ;\n  ns1:presents _:BN000000 .\nns3:User a owl:Class .\n"
  }
 }
```

```xml
 <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
 <callee id="6">
    <link href="/uaal/spaces/23/service/callees/6" rel="self"/>
    <callback>callbackURLorGCMkey</callback>
    <profile>@prefix owl: &lt;http://www.w3.org/2002/07/owl#&gt; .
 @prefix ns: &lt;http://www.daml.org/services/owl-s/1.1/Profile.owl#&gt; .
 @prefix ns1: &lt;http://www.daml.org/services/owl-s/1.1/Service.owl#&gt; .
 @prefix ns2: &lt;http://ontology.universAAL.org/ProfilingServer.owl#&gt; .
 @prefix ns3: &lt;http://ontology.universAAL.org/Profile.owl#&gt; .
 @prefix : &lt;http://www.daml.org/services/owl-s/1.1/Process.owl#&gt; .
 _:BN000000 ns1:presentedBy ns2:servA ;
  a ns:Profile ;
  ns:has_process ns2:servAProcess ;
  ns:hasResult [
    :withOutput (
      [
        a :OutputBinding ;
        :toParam ns2:argAo ;
        :valueForm &quot;&quot;&quot;
          @prefix : &lt;http://ontology.universAAL.org/Service.owl#&gt; .
          _:BN000000 a :PropertyPath ;
            :thePath (
              &lt;http://ontology.universAAL.org/Profile.owl#controls&gt;
            ) .
          &quot;&quot;&quot;^^&lt;http://www.w3.org/1999/02/22-rdf-syntax-ns#XMLLiteral&gt;
      ]
    ) ;
    a :Result
  ] ;
  ns:hasOutput (
    ns2:argAo
  ) .
 ns2:argAo a :Output ;
  :parameterType &quot;http://ontology.universAAL.org/Profile.owl#User&quot;^^&lt;http://www.w3.org/2001/XMLSchema#anyURI&gt; .
 ns2:servA a ns3:ProfilingService ;
  &lt;http://ontology.universAAL.org/uAAL.owl#instanceLevelRestrictions&gt; (
    [
      a owl:Restriction ;
      owl:allValuesFrom ns3:User ;
      owl:onProperty ns3:controls
    ]
  ) ;
  ns1:presents _:BN000000 .
 ns3:User a owl:Class .</profile>
 </callee>
```

==Notes==
<references />