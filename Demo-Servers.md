TSG has the following demo servers to use:

- Documentum Release - [http://release1.tsgrp.com](http://release1.tsgrp.com)
  - Built from trunk, on the 1st and 15th of every month
- Alfresco Release - [http://release2.tsgrp.com](http://release2.tsgrp.com)
  - Built from trunk, on the 1st and 15th of every month
- Hadoop Release (Reserved, not yet functional) - [http://release3.tsgrp.com](http://release3.tsgrp.com)
  - Built from trunk, on the 1st and 15th of every month

These servers should be used for most of our demos.  They are stable, reliable, and have been demoed many times.  If you are looking to do a demo of cutting edge features, consider using one of the [[Edge Servers]].  These servers are built nightly from the latest and greatest codebases.

## HPI Demos
Please keep the configs located at /hpi/default/configs pristine in the release environment.  This means that **No client specific objects types or other HPI configs** should be placed here.  

Do not change any of the configs in the release environments without talking to the HPI Product Manager.

## Client Demos
If you have a client specific demo, it's completely fine to use the release or edge environment provided that you are not adding any code to the application.  Your demo must be config-only.  If you need to update code to fake out a feature for a demo, use a different environment.

Client demo configs should be in /hpi/*my-client-demo*/configs

To create your configs, follow these steps:

1. Login to HPI on edge1 or edge2 as an hpi_administrator
1. Navigate to the Config Archiver in the admin.  Export the application configs.  It's up to you if you want user preferences to come along.  This will download a `default.zip`
1. Rename `default.zip` to something like `myclient-demo.zip`.  Use the Import tool to import the new configs.
1. Navigate to /hpi in either DA or Share to make sure the `/hpi/myclient-demo` folder was created successfully and `/hpi/default` is untouched.
1. Update permissions on the `user` and `configs` folders under `/hpi/myclient-demo` appropriately [as described here](https://github.com/tsgrp/HPI/wiki/Config-Archiver#application-id-creation---set-security).

Now, update the HPI appId on the deployed HPI instance by editing the `require-{hash}`.js and configure your demo!  [See this page](https://github.com/tsgrp/HPI/wiki/Building-and-Deploying-From-Source#organizing-a-new-hpi-project) for more information on setting the HPI app ID.

Before configuring, make a small change to something (ex: App Config) and make sure the modified date changes on the expected object (your demo config, not the config in `/hpi/default/configs`) just to be sure the app ID change has taken effect.

After your demo is complete, change the HPI app ID back to `default`.  Note that the Edge environments will do this automatically every night and the Release environments will automatically revert overnight on the 1st and 15th of every month.

Alternatively, you can copy `/hpi` to a separate `/myclient-demo` webapp.  If you go this route, you'll also need to modify a few items:

- In `assets\require-{hash}.js`
  - Uppdate the app id by searching for `{appId:"` (release2) or `"appId": "` (edge2) and change the value from `default` to whatever your new application ID is
  - Update the `"root"` property (look about 50 chars back from the appId) to modify the root URL to whatever you copied the hpi wabapp to (`myclient-demo` in the case above)
- In `/WEB-INF/jsp/index.jsp`
  - Update the base URL in the `<base>` tag as well as in the `CKEDITOR_BASEPATH`

Note - when going through this process, it's helpful to use the tomcat `/manager/html` application to start and stop individual applications vs. stopping the entire tomcat server.  This way, you can work on your client demo app without disturbing the core app.

## Demo Environment Users and Scenarios
**Note** - The dmadmin (Documentum) and admin (Alfresco) passwords are **not** available for general use.  You should NOT be logging in as these users for demos or edge testing!

The users below are already configured for use in the demo environments.  Feel free to use any of the "fake" users (like jhalpert and dschrute, etc).  Use your real TSG username if you're doing extensive testing.  Talk to the HPI product manager to create new users.  If everyone logs in as 'gsteimer', issues can arise!

Talk to the HPI Product Manager if you need passwords for the users below.

### Release1

#### Users
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | ballen, gsteimer, eryan, jhof, tparzgnat
**Active Wizard / Compliance Solution** | Wizard Administrators | ballen, gsteimer, eryan, tparzgnat, qdadmin1, qdadmin2
 | Wizard Contributors & Doc Editors | ballen, dschrute, eryan, gsteimer, jhalpert, jhof, tparzgnat, qdadmin1, qdadmin2, qdauthor1, qdauthor2
 | No Group (Consumers) | Any non wizard contributor or doc editor, including: jconsumer, qdconsumer1, qdconsumer2
**Insurance** | HPI Insurance (can create content) | ballen, eadjuster, gsteimer, jsupervisor, jhof
 | No Group (Consumers) | any non HPI Insurance user or wizard administrator, including: eryan, jconsumer, tparzgnat, etc.

### Release2

#### Users
Demo Type | Group | Users
--- | --- | ---
**HPI Admin** | HPI Administrators | gsteimer, ballen, jhof, tparzgnat
**Active Wizard / Compliance Solution** | Wizard Administrators | gsteimer, ballen, tparzgnat, qdadmin1, qdadmin2
 | Wizard Contributors & Doc Editors | abeecher, ballen, cobrien, dgrumieaux, dhartman, dschrute, gsteimer, jhalpert, mjackson, qdauthor1, qdauthor2
 | No Group (Consumers) | jconsumer, qdconsumer1, qdconsumer2
**Insurance** | HPI Insurance (can create content) | ballen, dhartman, dgiordano, gsteimer, jhof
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