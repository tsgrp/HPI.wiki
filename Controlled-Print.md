This page overviews setting up controlled print in OCMS.

## Repository Setup

### Documentum
### Types
Ensure that the latest dar is deployed to the target repository.  The following types should exist:

- `ocms_autonumber`
- `ocms_ctrl_print_audit`

### Folders
Two repository folders are required.  Set permissions such that any user that can execute a controlled print has write access to these folders.  

- **Temp folder** - temporarily stores the combined PDF in the repository.
  - Example location: `/hpi/Controlled Print/Temp`
  - Anyone with access to execute a controlled print should have `DELETE` access.
- **Audit storage folder** - folder where controlled print audit objects are stored
  - Example location: `/hpi/Controlled Print/Audit`
  - Anyone with access to execute a controlled print should have `WRITE` access

### Autonumber
Create an autonumber object to hold the next controlled print number.  This object can be called anything, but in the default configuration, it is called `controlledPrintAutonumber`.  Set the `current_number` attribute to the next number.  The interface will 0-pad this value.  So, for example, if you set the attribute to `1`, the next controlled print whill have a `controlled_print_id` of `000001`.

### Other Repositories
Note - as of the 3.2 release, other repositories are supported upon client request.

## OCMS Configuration
