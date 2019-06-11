## OCMS Config Updates

### Dashboard
After upgrading to 3.2, dashboard tabs may not have any dashlets configured.  Add dashlets back to their respective tabs and save.

Note that dashlet order is now based on the order of the dashlets in the "Enabled Dashlets" toss-across.  Simply drag dashlets to the desired order in this list to change the default order.

### Stage
After upgrading to 3.2, the configurations for "Launch In New Window" that are located in the "DocViewer" module configuration may not be working correctly for previous OpenAnnotate launch configurations. It is recommended to save this configuration again to validate the configs once again.

## Repository Updates
Other than latest model deployment (Ex: DAR, AMP):

### Alfresco shared properties
In the 3.2 release, move the root directory for shared properties to:

```
tomcat\shared\classes\alfresco\module\com.tsgrp.opencontent
```
