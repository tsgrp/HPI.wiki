Follow the steps on this page to setup Scanning paper documents into HPI.  Note that at this time, HPI only supports the **plugin** version of ICS, which will only work on Chrome and FireFox.  IE support will be added at a later time, upon client request.

Note - As of April 2015, Chrome and Firefox no longer support NPAPI plugins.  This means that Dynamsoft ImageCapture Suite will not longer work until we implement the HTML5 version.  The last version of Chrome that worked was Chrome 41.

## Install Scanner Drivers
You must have a TWAIN-compliant scanner plugged into your machine with the proper drivers installed in order to scan documents. 

For TSGers, talk to Tony about getting the portable Ambir bar scanner and software.

## Install Dynamsoft Image Capture Suite
- For TSGers, you can find ICS and license information in the setup/dynamsoft folder in SVN
  - TSG has a NFR (Not for Resale) license.  **DO NOT GIVE OUT** this license key.
- If you're evaluating HPI, go to https://www.dynamsoft.com/ to get a trial license.

1. Run the ImageCapture Suite 9.0 installation file.  There's nothing too tricky here - simple install.
1. Once finished, ensure you have an "Image Capture Suite 9.0" folder in your start menu.

Assuming HPI is already configured to use ICS, you should now be able to scan documents into HPI.  If ICS has not been setup, follow the steps below.

## Generate license key

1. Open up the Dynamsoft Licensing Tool (under Image Capture Suite 9.0 folder in your start menu)
1. Add License numbers for the ICS tool and OCR modules
1. Select the "Web TWAIN Plug-in" item in the table and click "Generate Key"
1. This will generate the key you need to enter in the HPI admin.

## Setup HPI
HPI must be setup with the license key for ICS.  Follow these steps:

1. Edit the Add Documents (HPI 2.1) or Bulk Import (HPI 2.2+) action
1. In the Advanced Properties section, change the "Allow Documents from Scanner" slider to "Yes"
1. Paste the license key from the 'Generate license key' section above into the textbox that pops up
1. Save the config
