The server specs required to run HPI vary based on client needs as well as the type of HPI being installed.  Below are some general guidelines and TSG recommendations.

**Application Components for Every Installation**
- HPI - web application
- OpenContent - web services layer

**Overall**
- Virtual servers are acceptable
- TSG recommends 64-bit architecture servers
- Servers can be load balanced for performance as well as HA/DR, however *sticky sessions* are required.  In other words, if a user accesses HPI on Server A, that HPI instance must communicate with the same OpenContent for the entire session.
- HPI can be installed as a Java Web Application (WAR) or as a JavaScript application on the web server.  If Single Sign-On (SSO) is required, then HPI must be installed as a WAR to a Java application server.
- As always, the more RAM the better.  TSG typically recommends at least a 2GB heap on the application server.
- OpenContent requires 256MB of PermGen space in the heap.  See the [OpenContent Install Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide#memory-requirements).

The following sections discuss requirements for each of the major HPI application categories:

## HPI for Alfresco


## HPI for Documentum


## HPI for Solr

**Additional Application Components**
- Apache Solr 4.x - typically installed to the same application server as OpenContent, but can be separate
- OpenMigrate - typically installed to the same machine as HPI / OpenContent, but can be separate.  This server must have access to Solr as well as the source repository.

**Notes**
- Plan hard drive space accordingly:
  - Cached content from the source repository - any PDFs, Word, Excel, etc files being cached
  - The Solr index - typically 10-20% of content size.  As a benchmark, one client had 20 million documents and an approximately 10GB Solr index.
- OpenMigrate should have at least 1-2GB of RAM depending on the migration size
- The application server running HPI/OpenContent should have at least 2GB of RAM.