Follow the steps on this page to setup Scanning paper documents into HPI.  Note that at this time, HPI only supports the **plugin** version of ICS, which will only work on Chrome and FireFox.  IE support will be added at a later time, upon client request.

## Install Dynamsoft Image Capture Suite
- For TSGers, you can find ICS and license information in the setup/dynamsoft folder in SVN
  - TSG has a NFR (Not for Resale) license.  **DO NOT GIVE OUT** this license key.
- If you're evaluating HPI, go to https://www.dynamsoft.com/ to get a trial license.

**Installation Instructions**

1. TBD

**Generate license key**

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

## Install Scanner Drivers
You must have a TWAIN-compliant scanner plugged into your machine in order to scan documents. 

For TSGers, talk to Tony about getting the portable Ambir bar scanner and software.