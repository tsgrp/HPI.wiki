Follow the steps on this page to setup Scanning paper documents into HPI. Currently, this functionality is set using HTML5 and Dynamic Web TWAIN (DWT) Version 12.


## Install Scanner Drivers
You must have a TWAIN-compliant scanner plugged into your machine with the proper drivers installed in order to scan documents. 

For TSGers, talk to Tony about getting the portable Ambir bar scanner and software.

## Install Dynamsoft Image Capture Suite
- For TSGers, you can find DWT and license information in the setup/dynamsoft folder in SVN
  - TSG has a NFR (Not for Resale) license.  **DO NOT GIVE OUT** this license key.
- If you're evaluating HPI, go to https://www.dynamsoft.com/ to get a 30 day trial license.

1. Run the DynamicWebTwainHTML5Edition.exe installation file.  There's nothing too tricky here - simple install.
1. Once finished, ensure you have a "Dynamic Web Twain SDK 12.0" folder in your start menu (C:\Program Files (x86)\Dynamsoft).

Assuming HPI is already configured to use DWT, you should now be able to scan documents into HPI.  If DWT has not been setup, follow the steps below.

## Setup HPI
HPI must be setup with the product key for DWT.  Follow these steps:

1. Edit the Bulk Import (HPI 2.2+) action
1. In the Advanced Properties section, change the "Allow Documents from Scanner" slider to "Yes"
1. Paste the license key from the 'Generate license key' section above into the textbox that pops up
1. Save the config

## Common Errors
1. Dynamic Web Twain is not installed
When navigating to the add Scanner Document feature, and the Dynamic Web Twain has not been installed then a Dynamsoft alert will appear and allow you to download the software. If the download link does not work, you need to manually install it using the steps above. If the message still appears after installation, please follow this link http://developer.dynamsoft.com/dwt/why-is-the-browser-prompting-me-to-install-the-scanning-service-repeatedly

1. Product Key is not installed or null
This results from the product key not being configured correctly in the HPI admin. Navigate to the appropriate Stage config and reenter the code ensuring there are no spaces. If the problem persists verify the key is being read in correctly by navigating to the bulkupload action and verify that the key being entered through the HPI admin is the same key reaching the scanner initialization. If the key is correct, consider contacting Dynamsoft Support. 