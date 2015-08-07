## Introduction
TSG's High Performance Interface (HPI) is a user-facing application that connects to an Enterprise Content Management (ECM) repository.  HPI communicates with [OpenContent](https://github.com/tsgrp/OpenContent) to execute all repository code.  In this way, HPI does not know of the ECM implementation and can be run against multiple back-end repositories.

## Technology and Architecture

![HPI High Level Design](https://raw.githubusercontent.com/tsgrp/hpi/master/wiki-images/hpi-hl-arch.jpg)

### Client Tier
HPI is a JavaScript application based on Bootstrap.js and jQuery that runs in a web browser.  Front end styling is relies on Twitter Bootstrap.  The [Active Wizard](https://github.com/tsgrp/ActiveWizard) exists as a module within HPI. 

### Server Tier
HPI Communicates with OpenContent via Ajax requests within the browser.  OpenContent processes the request against the configured repository and then returns the appropriate result.  Most of the time, the result is JSON data, but can sometimes be other data (ex: viewing a document sends the document's contents).

## Client Environment
HPI can run within any modern browser including:

- IE9+ - TSG Recommends IE10+ for performance and better HTML5 support.
- Recent versions of Firefox
- Recent versions of Google Chrome

HPI does not require any other browser plugins such as Java or Flash.  See the [[HPI Installation Requirements]] for more information.

## Server Environment
HPI can be run in a number of ways on the server.

### Application Server
HPI can be deployed as an `hpi.war` file and then run on any J2EE compliant application server.  This includes servers like Apache Tomcat and Oracle WebLogic.  If Single Sign-on (SSO) has been implemented for HPI, you must run HPI on an Application Server.

### Web Server
HPI can also be deployed to a webserver such as Apache or nginx.  As mentioned above, this is not an option if you have implemented SSO.

### Accounting for the Same Origin Policy
Since HPI executes as a JavaScript application in the browser and communicates with OpenContent on the server, you must account for the [Same-Origin Policy](https://en.wikipedia.org/wiki/Same-origin_policy).  There are two ways to handle this:

1. Deploy `hpi.war` to the same Application Server that's running OpenContent.  This ensures that HPI is sourced from the same server and port as OpenContent.
1. [Front all communication from HPI to OpenContent through a web server](https://github.com/tsgrp/hpi/wiki/Front-Tomcat-with-Apache-for-HPI).  For example, if HPI runs on port 80 and OpenContent runs on port 8080 (same server or different server), you must make both HPI and OpenContent accessible from a single host and port.  So:
  * `http://myserver1/hpi` is accessible by `http://myproxy/hpi`
  * `http://myserver2:8080/OpenContent` is accessible by `http://myproxy/OpenContent`