The pages below describe necessary steps for upgrading OCMS.  This page only covers versions 2.1 and above.

## All Upgrades
For all upgrades you must verify all configurations with the latest OCMS admin.  We recommend the following steps:

1. Read through all upgrade information here as well as in the Version Specific Information section below.
1. Backup your existing configs, most likely located in `/hpi/default/configs`.  Note - the addition of the `appId` in the path was added as of OCMS 3.0.  Pre this release, configs are located in `/hpi/configs`
1. Deploy the latest OCMS and OpenContent.  Optionally deploy the latest OpenAnnotate and Active Wizard Admin applications as well.
1. Follow any instructions specific to your new version (see below).
1. Login to OCMS as an Administrator and visit all areas of the admin, verifying and updating configs as directed in the version specific information below. 
1. Save all changes.

Note - the above steps should be executed in non-production environments first.  If upgrading from OCMS 3.0 or above, use the Config Archiver tool in OCMS admin to backup, archive, and deploy configs between environments.  For example:

1. Backup 3.x configs in the Dev environment
1. Deploy the latest OCMS application(s) to the Dev environment, update/add configurations and test
1. When satisfied, archive the configs and dev using the Config Archiver
1. Deploy the latest OCMS application(s) to a higher level environment (ex: QA) and import configs archived in the previous step

### Documentum
For all HPI upgrades for Documentum, you must install the new hpi DAR project unless directed by the version specific information below.

## Version Specific Information
[[Upgrading from 3.4 to 3.5]]

[[Upgrading from 3.3 to 3.4]]

[[Upgrading from 3.2 to 3.3]]

[[Upgrading from 3.1 to 3.2]]

[[Upgrading from 3.0 to 3.1]]

[[Upgrading from 2.5 to 3.0]]

[[Upgrading from 2.4 to 2.5]]

[[Upgrading from 2.3 to 2.4]]

[[Upgrading from 2.2 to 2.3]]

[[Upgrading from 2.1 to 2.2]]