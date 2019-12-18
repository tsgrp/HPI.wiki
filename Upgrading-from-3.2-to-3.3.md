## OCMS Config Updates
TBD

## Repository Updates

### Content Templates
Due to the updates related to Capture Templates, the object model around content templates was updated as part of the 3.3 release.  Prior to upgrading to 3.3, save any content templates from the repository locally, delete the templates in the repository and then re-create the templates after OCMS is upgraded with the 3.3 interface.

### Address Book JSON Changed
Address book now has the structure:
```
{
   "phoneContactBook": {
      "contacts":[
         {"username":null,"phoneNumber":"+1 123-456-7890","note":null},
         {"username":null,"phoneNumber":"+1 098-765-4321","note":null}
       ]
   },
   "emailContactBook": {
      "contacts":[
        {"username":null,"emailAddress":"test@tsgrp.com","note":null},
        {"username":null,"emailAddress":"test2@tsgrp.com","note":null}
      ]
   }
}
```
Previously the structure was: 
```
{
   "contacts":[
      {"username":null,"emailAddress":"test@tsgrp.com","note":null},
      {"username":null,"emailAddress":"test2@tsgrp.com","note":null}
   ]
}
```
There are three ways to handle this for an upgraded OCMS system:

1. Delete all existing Addressbook objects
1. Update OCMS to automatically upgrade an address book as it comes across objects in the old format
1. Create a script to be created to convert client's old phone book to the new version

