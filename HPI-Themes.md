# This page is being moved to the alfresco docuemntation

It's possible to change the theme that HPI uses in the Application Config within HPI admin.

## Changing Colors
To change the colors, simply navigate to the Application Config and update the color settings in the Themes section.  Remember that after saving any changes, you must refresh the page to see any changes.  Any users currently in the application would need to refresh as well.

## Updating the Default Colors
To change the default colors that result at the press of the "Restore Defaults" button in the Application Config, the values for each color pallet picker need to be updated in the restoreDefaultCss function in applicationconfig.js. After making the changes in the method, re-build the hpi.war and deploy it into your environment. 

If the default values are not updated, then when the "Restore Defaults" button is clicked HPI will default back to its out of the box color scheme. If you update the color pallet pickers are changed and the button is never clicked, then your updates to the color pallet pickers will take precedent.