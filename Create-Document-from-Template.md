Create document from template is a feature that allows a user to create new documents from existing content in their repository. This is a feature that can be configured in the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload).


## General Configuration

Enable this feature in the [Bulk Upload Action Configuration](https://github.com/tsgrp/hpi/wiki/Bulk-Upload#general-configuration). 

## Repository Requirements

In order to use this functionality there must be documents in the repository that have the Object Type: `hpiTemplate`. These objects must have a the attribute: `hpiTargetType` and it's value must be the **OC Name** of an Object Type configured in HPI.

## Creating and Managing Templates
First, ensure that the template type is configured in OCMS and available to create in the repository:

1. Go to the HPI Admin and select the "Object Type" tab
1. Add the Object Type `hpiTemplate`
1. Add the `hpiTemplate` Object Type to a form that is used for a [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload) (be sure to add the attribute `hpiTargetType` and make it a reqired attribute)

Next, navigate to a folder where you would like to place templates.  For example, this could be `/hpi/default/ocmsTemplates`, but doesn't have to be. **NOTE:** The security on this folder will determine who can create and manage templates.  Then, simply upload templates to the repository:

1. Execute the Bulk Upload action with the desired templates
  * Set the Object Type to the Template Type
  * Set the object name to the template name.  This is what users will see when creating a document from a template.
  * Set the `hpiTargetType` attribute on each template being uploaded. (This must be the **OC Name** of an Object Type configured in HPI)

## Usage

Once there are objects of type `hpiTemplate` in the repository a user can use this functionality while using the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload). 

1. Click the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload)
1. Click the **"Create Document from Template"** button in the lower right corner of the action
1. Select the target object type
1. Select the desired template(s)
1. Click "Next"

Then proceed with the rest of the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload).