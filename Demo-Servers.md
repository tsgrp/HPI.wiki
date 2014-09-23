TSG has the following demo servers to use:

- Documentum Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
  - Built from the HPI 2.1 Tag
- Documentum Edge - [http://edge1.tsgrp.com] (http://edge1.tsgrp.com)
  - Built nightly from trunk
- Alfresco Release - [http://release2.tsgrp.com](http://release2.tsgrp.com)
  - Built from the HPI 2.2 beta2 tag
- Alfresco Edge - [http://edge2.tsgrp.com](http://edge2.tsgrp.com)
  - Built on demand. Will eventually be built nightly from trunk.
- Solr Release - [http://release3.tsgrp.com](http://release3.tsgrp.com)
  - Built from the HPI 2.2 beta2 tag
- Solr Edge - [http://edge3.tsgrp.com](http://edge3.tsgrp.com)
  - Built on demand. Will eventually be built nightly from trunk.

## Out of the Box Demos
Please keep the configs located at /hpi/configs pristine, especially in the release environment.  This means that **No client specific objects types or other HPI configs** should be placed here.  

## Client Demos
If you have a client demo, it's completely fine to use the release or edge environment provided that you are not adding any code to the application.  Your demo must be config-only.  If you need to update code to fake out a feature for a demo, use a different environment.

Client demo configs should be in /hpi/*my-client-demo*

To create your configs, follow these steps:

1. Login to Webtop or DA on demos2.tsgrp.com or Share on release2 as an hpi_administrator
1. Navigate to /hpi and create a folder for your demo.  For example 'myclient-demo'.
1. Navigate to /hpi/configs and select all folders.
1. Copy the folders to /hpi/myclient-demo. 
1. If you accidentally move the configs rather than copy, immediately move them back to /hpi/configs and try again.

Now, in the HPI admin, switch OC's config directory to /hpi/my-client-demo and configure your demo!  After your demo is complete, please switch the config directory back to /hpi/configs.  Note that the Edge environment will do this automatically every night.

## User Login Information
The following users are available to use for demo purposes.  See the HPI Product Manager or Infrastructure Manager for password information.

**Note** - The dmadmin (Documentum) and admin (Alfresco) passwords are **not** available for general use.  You should NOT be logging in as these users for demos or edge testing!

### Release1
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | ballen, gsteimer, eryan, jhof, tparzgnat
**Active Wizard / Compliance Solution** | Wizard Administrators | ballen, gsteimer, eryan, tparzgnat, wizarduser1
 | Wizard Contributors & Doc Editors | bloblaw, jbourne, bgriffin, jhalpert, pbeesly, mscott, dschrute, wizarduser1, wizarduser2, wizardconsumer1, gsteimer, eryan, ballen, jhof, tparzgnat, wizarduser1, wizarduser2
 | No Group (Consumers) | Any other user, including: jconsumer, btee, mstein, gamin
**Insurance** | HPI Insurance (can create content) | eadjuster, jsupervisor
 | HPI Administrators (can create content) | see above
 | No Group (Consumers) | any non HPI Insurance user or wizard administrator, including: jconsumer, btee, mscott, dschrute, jhalpert, pbeesley, etc.

- release1.tsgrp.com
  - HPI Administrators / Wizard Administrators
    - hpiadmin1, ballen, gsteimer, eryan, jhof, tparzgnat
  - Other users
    - 

### Release2
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | gsteimer, ballen, jhof
**Active Wizard / Compliance Solution** | Wizard Administrators | gsteimer, ballen
 | Wizard Contributors & Doc Editors | abeecher, ballen, cobrien, dgrumieaux, dhartman, dschrute, gsteimer, jhalpert, jrubins, mbowen, mjackson
 | No Group (Consumers) | jconsumer
**Insurance** | HPI Insurance (can create content) | ballen, dgrumieaux, dgiordano, gsteimer, jhof
 | No Group (Consumers) | any non HPI Insurance user
**Engineering** | HPI Engineering (can create content) | ballen, gsteimer
 | No Group (Consumers) | any non HPI Engineering user

### Edge Environments
- edge1.tsgrp.com
  - HPI Administrators / Wizard Administrators
    - ballen, dgrumieaux, gsteimer, jhof (hpi admin only), hpiadmin1
  - Other users
    - mstein, cobrien, ldavid, doceditor1
- edge2.tsgrp.com
  - HPI Administrators
    - ballen, gsteimer, clewis
