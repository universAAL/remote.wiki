==Description==
This artefact provides a web interface mainly intended to offer AAL space configuration possibility from outside world. It acts as an HTTP Gateway for handling HTTP request
===Features===
* Asks for HTTP Basic Authentication
* Extracts BASE64 encoded user:pass values and asks for security.authorizer if the given data are correct. Upon receiving the response from authorizator it gives green or red light to proceed with the session.
* Offers a mean for defining URL where the servlet is registered and accessed by the web client
* Offers a mean for defining data directory where all the resources (to be served) reside
* Tracks all the offered services
===Artifacts===
==Installation==
==Configuration==