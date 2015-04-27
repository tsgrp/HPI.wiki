Create document from template is a feature that allows a user to create new documents from existing content in their repository. This is a feature that can be configured in the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload).


## General Configurateion

Enable this feature in the [Bulk Upload Action Configuration](https://github.com/tsgrp/hpi/wiki/Bulk-Upload#general-configuration). 

## Repository Requirments

In order to use this functionality there must be objects that exisit in the repository that have the Object Type: **hpiTemplate**. These objects must have a the attribute: **hpiTargetType** and it's value must be the **OC Name** of an Object Type configured in HPI.

#### How to Upload an **hpiTemplate**
   1. Go to the HPI Admin and select the "Object Type" tab
   2. Add the Object Type **hpiTemplate**
   3. Add the **hpiTemplate** Object Type to a form that is used for a [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload) (be sure to add the attribute **hpiTargetType** and make it a reqired attribute)
   4. Execute the Bulk Upload action with the desired tempmlates
       * Set the Object Type to **hpiTemplate**
       * Set the **hpiTargetType** attribute on each template being uploaded. (This must be the **OC Name** of an Object Type configured in HPI)

## Usage

Once there are objects of hpiTemplate in the repository a user can use this functionality while using the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload). 
   1. Click the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload)
   2. Click the **"Create Document from Template"** button in the lower right corner of the action
   3. Select the target object type
   4. Select the desired template(s)
   5. Click "Next"

Then proceed with the rest of the [Bulk Upload Action](https://github.com/tsgrp/hpi/wiki/Bulk-Upload).