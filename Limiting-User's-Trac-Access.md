## How To Limit a User's Trac Access

### Documentum
1. Create a ACL (trac_name_acl)
 - Add groups to ACL and give READ or WRITE permission
 - Give dm_world NONE permission
3. Apply new ACL to Trac, Stage and Search configs
 - Any user's not in the groups given READ/WRITE access should not be able to view the specified trac.

### Alfresco
Use Alfresco share to configure the needed permissions on the various configuration files under `/hpi/config/*`