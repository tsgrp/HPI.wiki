# Edit in OneDrive Action Setup
## Register OneDrive Application
### (Assumes user has a OneDrive Account)
1. Navigate to the [Microsoft account Developer Center](http://go.microsoft.com/fwlink/p/?LinkId=193157) and login.
1. Click on the "My apps" tab.
1. Click "Create application".
[[https://github.com/tsgrp/HPI/blob/master/wiki-images/onedrive-create1.png]]
1. Enter a name and click "I Accept".
[[https://github.com/tsgrp/HPI/blob/master/wiki-images/onedrive-create2.png]]
1. Select the API Settings tab.
1. Enter Redirect url(s) (example: http://localhost:8080/hpi/dummy/path).
1. Click Save.
[[https://github.com/tsgrp/HPI/blob/master/wiki-images/onedrive-create3.png]]
1. In the newly registered application click on the App Settings Tab. This is where you will find your ClientId.
[[https://github.com/tsgrp/HPI/blob/master/wiki-images/onedrive-create4.png]]

## Configure Action in HPI
### (CheckoutToOneDrive, CheckinFromOneDrive, CancelCheckout)
1. Select the action.
1. Enter the ClientId and the Redirect URL from the newly registered Application. (for the CancelCheckout action select "yes" on the slider asking whether or not to check OneDrive).
1. Click Save Config.

[[https://github.com/tsgrp/HPI/blob/master/wiki-images/onedrive-hpi.png]]
