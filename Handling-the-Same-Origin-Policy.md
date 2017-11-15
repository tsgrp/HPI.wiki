Since HPI executes as a JavaScript application in the browser and communicates with OpenContent on the server, you must account for the [Same-Origin Policy](https://en.wikipedia.org/wiki/Same-origin_policy).  There are two ways to handle this:

1. Deploy `hpi.war` to the same Application Server that's running OpenContent.  This ensures that HPI is sourced from the same server and port as OpenContent.  Note - for this to work, the application server port must be accessible to the end user's browser.
1. [Front all communication from HPI to OpenContent through a web server](https://github.com/tsgrp/hpi/wiki/Front-Tomcat-with-Apache-for-HPI).  For example, if HPI runs on port 80 and OpenContent runs on port 8080 (same server or different server), you must make both HPI and OpenContent accessible from a single host and port.  So:
  * `http://myserver1/hpi` is accessible by `http://myproxy/hpi`
  * `http://myserver2:8080/OpenContent` is accessible by `http://myproxy/OpenContent`