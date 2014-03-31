**NOTE** - this guide is in development and not complete

## Download
Download HPI from the [TSG downloads page](http://www.tsgrp.com/misc/SourceCode.jsp)

## Documentum Installation

### OpenContent
Please refer to the [OpenContent Installation Guide](https://github.com/tsgrp/OpenContent/wiki/Installation-guide) for information on how to install OpenContent.

### OpenAnnotate (Optional)

### HPI
Update before install:

### Repository Setup
The following DARs must be installed to the repository that OpenContent will be connecting to.  Note that you must use Composer 7.1 or above to perform the install.  Either the eclipse or headless versions of Composer can be used.  Install the DAR files in the order listed below:

1. hpi.dar
1. HPI Getting Started.dar

The getting started DAR is technically not required, but provides a good starting point for HPI configuration files.  It is recommended to use the default configuration and tweak it to your needs.

## Alfresco Installation
Notes:

- create hpi_administrators group
- Will need to run webscript (or ACP?) to setup /hpi folder