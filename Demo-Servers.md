TSG has the following demo servers to use:

- Documentum Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
  - Built from the HPI 2.1 Tag
- Documentum Edge - [http://edge1.tsgrp.com] (http://edge1.tsgrp.com)
  - Built nightly from trunk
- Alfresco Release - [http://release2.tsgrp.com](http://release2.tsgrp.com)
  - Built from the HPI 2.2 beta2 tag
- Alfresco Edge - [http://edge2.tsgrp.com](http://edge2.tsgrp.com)
  - Reserved for future use.  Currently non-operational.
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

## Demo Environment Users and Scenarios
**Note** - The dmadmin (Documentum) and admin (Alfresco) passwords are **not** available for general use.  You should NOT be logging in as these users for demos or edge testing!

### Release1

#### Users
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | ballen, gsteimer, eryan, jhof, tparzgnat
**Active Wizard / Compliance Solution** | Wizard Administrators | ballen, gsteimer, eryan, tparzgnat, wizarduser1
 | Wizard Contributors & Doc Editors | bloblaw, jbourne, bgriffin, jhalpert, pbeesly, mscott, dschrute, wizarduser1, wizarduser2, wizardconsumer1, gsteimer, eryan, ballen, jhof, tparzgnat, wizarduser1, wizarduser2
 | No Group (Consumers) | Any other user, including: jconsumer, btee, mstein, gamin
**Insurance** | HPI Insurance (can create content) | eadjuster, jsupervisor
 | HPI Administrators (can create content) | see above
 | No Group (Consumers) | any non HPI Insurance user or wizard administrator, including: jconsumer, btee, mscott, dschrute, jhalpert, pbeesley, etc.

#### Demo Notes
TODO...

### Release2
#### Users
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

#### Demo Notes
**AW / Compliance Solution** 
- Use any form if you're doing a generic demo.  We have the Corrective Action Request and Simple CR forms out there
- For the Compliance solution, I use the TSG-### documents.  Just search for Document Number = 'TSG' and Status = 'Effective' and that should get you off to a good start.  Use the Simple CR form.

**Insurance Demo**
- Search for policies based on policy ID or Policy year 2014
  - Remember we have that search tokenization issue with Alfresco, so searching for '12' will not work.  You have to search for '12*'
- The 121212 policy and it's associated claims is good for client demos
- You can use the 777777 policy, but just know that I use that policy for my release2 testing

**Engineering Solution**
- Check to see what template folders exist by searching template folders for '*'
- If you want to create a template folder, make sure it doesn't already exist. The code will fail if it does.  
- Typically, this demo involves creating a new folder to show how the project starts.  Some notes:
  - Use the header action and choose engineering, project folder
  - Make sure the project type has an associated templates folder
  - Set the client to whatever you want
  - Set the project number to something unique.
  - The resulting folder will be named with the above three attributes.  If your combo isn't unique the create folder process will fail. 

### Edge Environments
- Edge1
  - HPI Administrators / Wizard Administrators
    - ballen, dgrumieaux, gsteimer, jhof (hpi admin only), hpiadmin1
  - Other users
    - mstein, cobrien, ldavid, doceditor1
- Edge2 (N/A)