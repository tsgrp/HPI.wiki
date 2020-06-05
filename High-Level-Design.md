## Introduction
TSG's OpenContent Management Suite (OCMS)  is a user-facing application that connects to an Enterprise Content Management (ECM) repository.  OCMS communicates with [OpenContent Services](https://github.com/tsgrp/OpenContent) to execute all repository code.  In this way, OCMS does not know of the ECM implementation and can be run against multiple back-end repositories.

## Technology and Architecture

![High Level Design](https://raw.githubusercontent.com/tsgrp/HPI/master/wiki-images/ocms-hl-arch-3.4.png)

### Client Tier
OCMS is a JavaScript application based on Backbone.js and jQuery that runs in a web browser.  Front end styling is relies on Twitter Bootstrap.  OCMS also integrates a number of other TSG products:

- [Alfresco Enterprise Viewer](https://github.com/tsgrp/OpenAnnotate) (Previously OpenAnnotate, can also be deployed standalone, outside of OCMS)
- [Alfresco Enterprise viewer Video](https://github.com/tsgrp/OpenAnnotateVideo) (Previously OpenAnnotate Video)
- [Active Wizard](https://github.com/tsgrp/ActiveWizard) 

The client tier communicates to with OpenContent Services on the server tier via the REST web services API.

### Server Tier
Upon receiving the REST request from OCMS, OpenContent processes it against the configured repository and then returns the appropriate result.  Most of the time, the result is JSON data, but can sometimes be other data (ex: viewing a document sends the document's content).

## Client Environment
OCMS does not require any other browser plugins such as Java or Flash.  See the [[Installation Requirements]] for more information.

## Server Environment
OCMS can be run in a number of ways on the server:

### Application Server
OCMS can be deployed as an `ocms.war` file and then run on any J2EE compliant application server.  This includes servers like Apache Tomcat and Oracle WebLogic.  If Single Sign-on (SSO) is being used, you must run on an Application Server.

### Web Server
OCMS can also be deployed to a webserver such as Apache or nginx.  As mentioned above, this is not an option if you have implemented SSO.

### Same-Origin Policy
When deploying OCMS to a server other than where OpenContent is deployed, be aware of [[Handling the Same Origin Policy]].