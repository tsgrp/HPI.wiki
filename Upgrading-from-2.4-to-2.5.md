Note - HPI 2.5 is currently in development.  This guide is subject to changes as development continues.

## HPI Config Updates
When migrating an existing HPI application from 2.4 to 2.5, it is recommended to backup your existing `/hpi/configs` folder, and then reconfigure HPI.  The following strategy is recommended:

1. Install HPI 2.5 in a QA or Test environment
1. Configure HPI based on your existing production environment
1. Upgrade the production environment to HPI 2.5
1. Port the configurations from QA/Test to Production.