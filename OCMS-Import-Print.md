Note - this is a new feature in the 3.4 release.  This page is under development.

This feature gives users the ability to "print" to the OCMS repository.  In order to make this work, a printer must be set up on the user's machine to print to OCMS.  After printing to OCMS, the user can then utilize the normal Bulk Upload action to select prints to add to a folder/case in OCMS.

## Setup Notes

1. Choose a location in the repository where temp print objects should be located.  Users must have full Read/Write/Delete access on this folder.
1. Install PDFCreator and setup the printer.  The free way to install this must be executed on each individual client machine. A server-based option is available, but an associated license is required.
1. For the free local installation, set up the `.bat` script that PDF Creator will utilize.  See the `setup\print-to-repo` folder in OCMS source for an example script.
1. Configure bulk upload to look for Temp Print objects using the OCMS Admin.

Additional instructions are found in [this google doc](https://docs.google.com/document/d/174ZKzahX1fjCMY5U3ndwVLnkUTUJ0c4Fx6tr4P0gT9s/edit#) 
