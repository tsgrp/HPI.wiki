## Alfresco
No updates needed.

## Documentum
Aside from installing the updated hpi.dar (which will most likely be required for every HPI release, the following items should be evaluated during the upgrade:

### hpi_emailed relationship type
In HPI 2.2, the hpi_emailed relationship type changed slightly.  In the 2.2 codebase, we expect the hpi_email_message object to be the parent type in the relationship and dm_document to be the child type.  HPI 2.1 was reversed.  If you are upgrading from 2.1 to 2.2 and use the hpi_emailed relationship, you'll have to swap the object ID's in all of the dm_relation objects where the relation_name is 'hpi_emailed'.  This can be done in a number of ways:

- Write up a quick Java main to query the objects and make the updates.
- Make the updates via DQL.  In the past, we've used an excel spreadsheet to dump the data and generate the queries quickly.

### Max Search Results Feature
If you plan on using the max search results feature in any of your tracs, follow the `server.ini` instructions on the installation guide in the [repository setup] (https://github.com/tsgrp/hpi/wiki/Installation-guide#repository-setup) section

### hpi_email_message TBO
The TBO and related jar definitions for iText and Apache POI must be removed from the repository.  If this TBO is left in place, emails will have attachments pulled off twice - once by HPI/OC and once by the TBO. 
