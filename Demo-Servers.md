TSG has the following demo servers to use:

- Documentum Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
  - Built from the HPI 2.1 Tag
- Alfresco Release - [http://release2.tsgrp.com](http://release2.tsgrp.com)
  - Built from the HPI 2.2 beta2 tag
- Solr Release (Reserved, not yet functional) - [http://release3.tsgrp.com](http://release3.tsgrp.com)
  - Built from the HPI 2.2 beta2 tag

These servers should be used for most of our demos.  They are stable, reliable, and have been demoed many times.  If you are looking to do a demo of cutting edge features, consider using one of the [[Edge Servers]].  These servers are built nightly from the latest and greatest codebases.

## HPI Demos
Please keep the configs located at /hpi/configs pristine in the release environment.  This means that **No client specific objects types or other HPI configs** should be placed here.  

Do not change any of the configs in the release environments without talking to the HPI Product Manager.

## Client Demos
If you have a client specific demo, it's completely fine to use the release or edge environment provided that you are not adding any code to the application.  Your demo must be config-only.  If you need to update code to fake out a feature for a demo, use a different environment.

Client demo configs should be in /hpi/*my-client-demo*

To create your configs, follow these steps:

1. Login to Webtop or DA on demos2.tsgrp.com or Share on release2 as an hpi_administrator
1. Navigate to /hpi and create a folder for your demo.  For example 'myclient-demo'.
1. Navigate to /hpi/configs and select all folders.
1. Copy the folders to /hpi/myclient-demo. 
1. If you accidentally move the configs rather than copy, immediately move them back to /hpi/configs and try again.

Now, in the HPI admin, switch OC's config directory to /hpi/my-client-demo and configure your demo!  After your demo is complete, please switch the config directory back to /hpi/configs.  Note that the Edge environments will do this automatically every night.

## Demo Environment Users and Scenarios
**Note** - The dmadmin (Documentum) and admin (Alfresco) passwords are **not** available for general use.  You should NOT be logging in as these users for demos or edge testing!

The users below are already configured for use in the demo environments.  Feel free to use any of the "fake" users (like jhalpert and dschrute, etc).  Use your real TSG username if you're doing extensive testing.  Talk to the HPI product manager to create new users.  If everyone logs in as 'gsteimer', issues can arise!

Talk to the HPI Product Manager if you need passwords for the users below.

### Release1

#### Users
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | ballen, gsteimer, eryan, jhof, tparzgnat
**Active Wizard / Compliance Solution** | Wizard Administrators | ballen, gsteimer, eryan, tparzgnat, wizarduser1
 | Wizard Contributors & Doc Editors | bloblaw, jbourne, bgriffin, jhalpert, pbeesly, mscott, dschrute, wizarduser1, wizarduser2, wizardconsumer1, gsteimer, eryan, ballen, jhof, tparzgnat, wizarduser1, wizarduser2
 | No Group (Consumers) | Any non wizard contributor or doc editor, including: jconsumer, btee, mstein, gamin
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