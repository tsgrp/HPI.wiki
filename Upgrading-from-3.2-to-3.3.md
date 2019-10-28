## OCMS Config Updates
TBD

## Repository Updates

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
A script will need to be created to convert a client's old phone book to the new version

