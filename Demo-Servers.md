TSG has the following demo servers to use:

- Documentum Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
  - Built from the HPI 2.1 Tag
- Documentum Edge - [http://edge1.tsgrp.com] (http://edge1.tsgrp.com)
  - Built nightly from trunk
- Alfresco Release - [http://release2.tsgrp.com](http://release2.tsgrp.com)
  - Built on demand.  Will eventually be pinned to the HPI 2.2 tag
- Alfresco Edge - [http://edge2.tsgrp.com](http://edge2.tsgrp.com)
  - Built on demand. Will eventually be built nightly from trunk.
- Solr Release - [http://release3.tsgrp.com](http://release3.tsgrp.com)
  - Built on demand.  Will eventually be pinned to the HPI 2.2 tag
- Solr Edge - [http://edge3.tsgrp.com](http://edge3.tsgrp.com)
  - Built on demand. Will eventually be built nightly from trunk.

## Out of the Box Demos
Please keep the configs located at /hpi/configs pristine, especially in the release environment.  This means that **No client specific objects types or other HPI configs** should be placed here.  

## Client Demos
If you have a client demo, it's completely fine to use the release or edge environment provided that you are not adding any code to the application.  Your demo must be config-only.  If you need to update code to fake out a feature for a demo, use a different environment.

Client demo configs should be in /hpi/*my-client-demo*

To create your configs, follow these steps:

1. Login to Webtop or DA on demos2.tsgrp.com as an hpi_administrator
1. Navigate to /hpi and create a folder for your demo.  For example 'myclient-demo'.
1. Navigate to /hpi/configs and select all folders.
1. Choose Edit -> Add to Clipboard
1. Navigate to /hpi/myclient-demo
1. Choose Edit -> **Copy Here**.  If you accidentally move the configs rather than copy, immediately move them back to /hpi/configs and try again.

Now, in the HPI admin, switch OC's config directory to /hpi/my-client-demo and configure your demo!  After your demo is complete, please switch the config directory back to /hpi/configs.  Note that the Edge environment will do this automatically every night.

## User Login Information
The following users are available to use for demo purposes.  See the HPI Product Manager or Infrastructure Manager for password information.

**Note** - The dmadmin (Documentum) and admin (Alfresco) passwords are **not** available for general use.  You should NOT be logging in as these users for demos or edge testing!

- release1.tsgrp.com
  - HPI Administrators / Wizard Administrators
    - hpiadmin1
    - ballen
    - gsteimer
    - eryan
    - jhof
    - tparzgnat
  - Other users
    - bloblaw
    - jbourne
    - bgriffin
    - jhalpert
    - pbeesly
    - mscott
    - dschrute
    - wizarduser1
    - wizarduser2
    - wizardconsumer1
- edge1.tsgrp.com
  - HPI Administrators / Wizard Administrators
    - ballen
    - dgrumieaux
    - gsteimer
    - jhof (hpi admin only)
    - hpiadmin1
  - Other users
    - mstein
    - cobrien
    - ldavid
    - doceditor1
- release2.tsgrp.com
  - HPI Administrators
    - ballen
    - gsteimer
    - clewis
- edge2.tsgrp.com
  - HPI Administrators
    - ballen
    - gsteimer
    - clewis

