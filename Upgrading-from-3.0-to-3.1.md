Note - this is a working document as 3.1 is still in development.
## OCMS Config Updates

### Active Wizard Supporting Docs
See below - update the relationship to display the `title` attribute rather than the `name`

## Action Configurations
TBD

## Repository Updates

### Active Wizard Supporting Docs
In OCMS 3.1, we updated supporting documents to include a timestamp ISO in the object name.  This prevents errors with duplicate file names in the same folder since all supporting docs for a form are stored in the form's folder.  In the new paradigm, the object name will include the hash, whereas the title will not.  More than likely, you'll want to update the relationship to display the title attribute so the timestamp is not visible to the user.

#### Alfresco
Run the script located in `setup\alfresco\upgrade\setPSISupportingDocsTitleToObjectName.js` prior to users creating any supporting documents in OCMS 3.1+

#### Documentum & Hadoop
Scripts are TBD.  In the meantime, keeping the relationship set to `name` is the only option