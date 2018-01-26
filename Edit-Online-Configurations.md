HPI has the capability to edit documents online leveraging either the Google Drive or Microsoft OneDrive cloud solutions. In order to enable this functionality, you must have the **checkoutToCloudService** and **checkinFromCloudService** document actions configured in your trac's DocViewer stage actions.

The configs for these actions will require you to specify either Google Drive or OneDrive as your cloud solution of choice.

Once your cloud solution has been chosen, the following steps must be completed in order to integrate your selected cloud solution with HPI:

## Google Drive

Reference: https://developers.google.com/identity/protocols/OAuth2UserAgent

1. Create a Google Project:

* Access the following link: https://console.developers.google.com/apis/library 
* If not already, sign-in to your Google Drive account associated with your HPI application.
* Click on 'Select a Project' and create a new project from the menu that appears.

2. Enable Drive within your newly created Google Project:

* Navigate back to the Google API Library: https://console.developers.google.com/apis/library
* From the list of Google APIs, choose 'Google Drive API.'
* Click 'Enable' on the menu screen that appears.

3. Create a Client ID:

* Click on the Credentials tab from the Google API Library home.
* Click on 'Create Credentials' and select 'OAuth client ID' from the dropdown that appears.
* Select 'Web Application' as the Application Type.
* In the 'Authorized JavaScript Origin' sections that appears, input the domain origin of your HPI application.
* Click 'Create' and Google should present you with a Client ID and Client Secret.

4. Copy the Client ID in to HPI to authorize the application access to Google Drive:

* Navigate to HPI Admin > Views > Stage > {YOUR TRAC} and select DocViewer from the Configure Stage Modules dropdown.
* In the Available Actions section, select checkinFromCloudService and select 'Google Drive' as your cloud service to Edit online with.
* Input the Client ID that you generated in the previous step in to the config for this action.
* Once finished, select checkoutFromCloudService and input the Client ID in to the config for this action.
* Lastly, select the cancelCheckout action from the list of available action, choose Google Drive as the Cloud Service and input the Client ID in to the GoogleDrive Client ID field.
* Save the config.

## Microsoft OneDrive

Refer to: https://github.com/tsgrp/HPI/wiki/Edit-in-OneDrive-Action-Setup